# VPN Tunnel Recovery and Alert-Path Gaps Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ensure a WAN outage can no longer take the download jail and chat's web access offline for eight hours, and close the two healthchecks.io checks that were silently never configured.

**Architecture:** A new `wg-watchdog` oneshot on svc-download reads the WireGuard handshake age every 2 minutes. When the tunnel has gone stale, it rebinds wg0's source port, which makes the router create a fresh NAT state. If rebinding does not help, it alerts. The leak-canary reuses the watchdog's `--status` mode so its UNVERIFIED alert says whether the tunnel itself is down. On the healthchecks side, the two missing checks get created, and a verify assert names the keys each host must carry, so "never configured" can no longer read as "working".

**Tech Stack:** bash (rendered Jinja templates), systemd units/timers, Ansible, Python 3 gates under `tests/` (discovered by `tests/run_gates.py` via `GATE_GROUP`).

**Spec:** No separate spec. The incident record below is the spec, taken from the 2026-12-07 investigation.

## Incident record (2026-12-07)

| Time (EST) | Event |
|---|---|
| 00:46:07 | Last WireGuard handshake from svc-download (wg0 in netns `vpn`) to Mullvad `us-chi-wg-316` 173.249.255.127:51820, sent from local port 54189. |
| 00:47–01:55 | Whole-house WAN outage. Afterwards the house had a different public IP: Tailscale's STUN reported a new address. |
| 00:50 onward | `leak-canary` reports egress UNVERIFIED (http=000). It reaches the alert limit (8) at 02:42 and alerts every 15 min after that. |
| 01:00 onward | `homelab-chat-egress` on svc-infra fails. chat's proxy is tinyproxy inside the same jail. |
| 01:55 | Tailscale recovers by itself. WireGuard does not: an initiation every 5 s and zero bytes received for 7h38m. |
| 04:02 | Nightly verify fails. On svc-download the egress-identity check is the **first** task, so every check after it went unmeasured. On svc-infra the cause is the failed chat-egress unit. |
| 08:37 | `wg set wg0 listen-port 48825` gets a handshake within 2 s. This confirms a stale router NAT state, and rules out an account or key problem on Mullvad's side. |

Impact: every `dl-*` app had no internet for about 8 hours, and so did chat's web search and fetch. It failed closed: no leak.

Two healthchecks.io gaps were found on the same day: `HC_PING_TAILNET_ROUTE` (svc-media) and `HC_PING_SCAN` (svc-infra) were never set. Every ping for them was skipped, and only a journal warning noted it. With them set, the 67-minute outage would have produced an external alert.

## Global Constraints

- Follow CLAUDE.md's change workflow for every branch: branch → `make validate` → iterate → commit → `git status --porcelain` empty → `make deploy-proof TARGET=<vm>` → `make verify` → ff-merge to `main` → push → delete branch and worktree.
- Stage explicit paths only (never `git add -A`). Never print vault values, ping UUIDs or WireGuard keys.
- Severe alerts (`high`/`urgent`) publish via `topic="${NTFY_ALERT_TOPIC:-${NTFY_TOPIC}}"`, and every script that sets a `Priority:` header is listed in `ALERT_TEMPLATES` in `tests/validate_alert_topics.py`.
- Every timer-triggered unit gets OnFailure coverage, as `tests/validate_onfailure.py` enforces.
- Checks are tri-state: exit 0 for OK, 1 for a real failure, 2 for CANNOT LOOK. "Could not look" must never read as OK.
- `Type=oneshot` units set `TimeoutStartSec`. Do not use `ConditionPath*` as a gate, because a condition failure counts as success.
- Deploy from a worktree using the recipe in memory `estate-metrics-shipped`: symlink `.venv`, `inventory/group_vars/all/vault.yml` and `.vault_pass` from the primary clone, and export `ANSIBLE_COLLECTIONS_PATH=<primary>/collections`. Wrap deploys in `caffeinate -i`, and add `USE_VAULT_FILE=1`.

## Review Focus

1. **Handshake timestamp `0` (never handshaked):** for example right after `vpn-netns` restarts or at boot. Expect it to be treated as stale and rebound, which is harmless. It must not be read as "epoch 0 = 56 years ago → alert immediately". This is covered by Task 1 case `never`.
2. **The watchdog firing during planned maintenance**, when `vpn-netns` is stopped. Expect exit 2 CANNOT LOOK and OnFailure, the same as leak-canary today; the runbook says to stop both timers. This is covered by Task 1 case `no_netns`.
3. **A rebind that picks the port already in use.** Expect the new port to differ from the old one. This is covered by Task 1 case `stale_first`, which asserts `new != old`.
4. **The Mullvad relay is genuinely gone**, or the account has expired. Rebinding can never help there, so expect an escalation to a high alert naming Mullvad as the next suspect, not endless silent rebinds. This is covered by Task 1 case `stale_limit`.
5. **A future firewall edit that pins the source port** in host-backstop would silently break the rebind. Expect the build to fail. This is covered by Task 1's backstop assertion.

---

## Part A — branch `fix/vpn-tunnel-recovery` (this worktree)

### Task 1: `wg-watchdog` script and its gate

**Files:**
- Create: `roles/svc_download/templates/wg-watchdog.sh.j2` → deployed to `/usr/local/sbin/wg-watchdog.sh`
- Create: `tests/validate_wg_watchdog.py` (`GATE_GROUP = "shell"`)
- Modify: `tests/validate_alert_topics.py` (add the template to `ALERT_TEMPLATES`)

**Interfaces:**
- Produces: `wg-watchdog.sh` with no arguments, meaning check and repair. Exit codes:
  - 0: fresh, or stale and rebound but still below the limit.
  - 1: stale at or past the limit, and the alert was sent.
  - 2: CANNOT LOOK or CANNOT ACT.
- Produces: `wg-watchdog.sh --status`, which is read-only. It prints exactly one line to stdout and never rebinds or posts. Exit codes are 0 up, 1 down, 2 unknown. The line formats are:
  - `tunnel up: last handshake <N>s ago`
  - `tunnel DOWN: last handshake <HH:MM:SS> (<N>s ago)`, or `tunnel DOWN: no handshake since wg0 was created`
  - `tunnel state unknown: <reason>`

  Task 2 consumes this.
- Variables: rendered inline with `| default(...)`, the same way `leak_canary_egress_unverified_limit` is, so there is no group_vars edit.
  - `wg_watchdog_stale_seconds | default(300)`. Reasoning: with `PersistentKeepalive = 25` there is always traffic, so WireGuard rekeys every 120 s and abandons a session at 180 s. 300 s is past both.
  - `wg_watchdog_alert_after | default(4)`, meaning consecutive stale runs. At a 2-minute timer that alerts about 13 minutes after the tunnel dies.
- State: `/var/lib/wg-watchdog/stale-count` (an integer) and `/var/lib/wg-watchdog/stale-since` (ISO time of the first stale run). The directory is overridable through the env var `WG_WATCHDOG_STATE_DIR`, which the test uses.

- [ ] **Step 1: Measure the healthy cadence before trusting 300 s.** On svc-download, sample `sudo ip netns exec vpn wg show wg0 latest-handshakes` every 10 s for 6 minutes and record the maximum age. Expected: a maximum of about 125 s or less. If it exceeds 200 s, raise `wg_watchdog_stale_seconds` to max + 120 and record the measurement in the template comment.

- [ ] **Step 2: Write the gate.** Shape it after `tests/validate_tailnet_route.py`:
  - `render()` replaces the two `{{ … | default(N) }}` expressions with their defaults, replaces the `{{ ansible_managed | comment }}` line, and fails on any leftover Jinja.
  - Each case runs the rendered script under `bash`, with stubs first on PATH: `ip`, `curl`, `logger`.
  - The `ip` stub answers `netns exec vpn wg show wg0 latest-handshakes` from a fixture (`<pubkey>\t<epoch>`, or an exit-code fixture), answers `... wg show wg0 listen-port` with `54189`, and appends every `... wg set wg0 listen-port N` call to `$TMP/rebinds`.
  - The `curl` stub appends its `-H Priority:` header, URL and body to `$TMP/posts`.

  The cases, with ages relative to now:

| case | fixture | prior stale-count | expect exit | expect rebinds | expect posts |
|---|---|---|---|---|---|
| `fresh` | age 30 | absent | 0 | none | none |
| `stale_first` | age 1000 | absent | 0 | exactly 1, port in 49152–65535 and ≠ 54189 | none; stale-count = 1 |
| `never` | epoch `0` | absent | 0 | exactly 1 | none |
| `stale_limit` | age 1000 | 3 | 1 | exactly 1 | 1 post, `Priority: high`, URL ends `/$NTFY_ALERT_TOPIC`, body contains `since` and `Mullvad` |
| `recovered` | age 30 | 2 | 0 | none | 1 post, `Priority: default`, body contains `recovered`; stale-count and stale-since removed |
| `no_netns` | `ip netns exec` exits 1 | absent | 2 | none | none; stdout or log contains `CANNOT LOOK` |
| `two_peers` | two lines | absent | 2 | none | none |
| `rebind_fails` | age 1000, `wg set` exits 1 | absent | 2 | 1 attempted | none; contains `CANNOT ACT` |
| `status_up` | `--status`, age 30 | absent | 0 | none | none; stdout starts `tunnel up:` |
| `status_down` | `--status`, age 1000 | 3 | 1 | **none** | **none**; stdout starts `tunnel DOWN:` |

  Plus one static assertion. In `roles/svc_download/templates/host-backstop.nft.j2`, the line accepting `@mullvad_wg` must match `ip daddr @mullvad_wg udp dport @mullvad_ports accept` and contain no `sport`. The rebind depends on it.

  Plus a positive control: if `fresh` and `stale_first` produce identical results, fail. A script that had become a no-op would otherwise pass every "expect none" row.

- [ ] **Step 3: Run it and confirm it fails.** Run `python3 tests/validate_wg_watchdog.py`. Expected: FAIL, because the template is missing.

- [ ] **Step 4: Implement `roles/svc_download/templates/wg-watchdog.sh.j2`.**
  - Use `set -uo pipefail` and the same `alert()` idiom as `leak-canary.sh.j2`: logger, then curl to `${NTFY_URL}/${topic}` with optional bearer.
  - Pick the new port as `49152 + RANDOM % 16384`, and redraw while it equals the old one. Use an explicit port, not `listen-port 0`, because the explicit form is what was proven live on 2026-12-07.
  - Rebinding changes only the UDP source port. Say in a header comment that routes, the netns and the leak-canary invariants are untouched. The header also records this incident in two lines.
  - On reaching the limit, the high alert body says the tunnel has been down since `stale-since`, that N rebinds did not help, and to check the Mullvad account expiry and device list, and whether the relay is still listed.

- [ ] **Step 5: Run the gate and confirm it passes.** Run `python3 tests/validate_wg_watchdog.py && python3 tests/validate_alert_topics.py`. Expected: both PASS.

- [ ] **Step 6: Commit.**
```bash
git add roles/svc_download/templates/wg-watchdog.sh.j2 tests/validate_wg_watchdog.py tests/validate_alert_topics.py
git commit -m "feat: rebind the Mullvad tunnel's source port when its handshake goes stale"
```

### Task 2: units, deploy wiring, verify, and leak-canary wording

**Files:**
- Create: `roles/svc_download/files/wg-watchdog.service`, `roles/svc_download/files/wg-watchdog.timer`
- Modify: `roles/svc_download/tasks/files.yml`:
  - add `wg-watchdog.sh` to the "Render operational scripts" loop
  - add a state-dir task for `/var/lib/wg-watchdog` (mode 0750)
  - add both units to the "Install download timers and oneshot units" loop
- Modify: `roles/svc_download/tasks/apps.yml`, near line 122: enable and start `wg-watchdog.timer` exactly as `leak-canary.timer` is.
- Modify: the OnFailure wiring, wherever `leak-canary.service` gets it (follow `tests/validate_onfailure.py`).
- Modify: `roles/svc_download/templates/leak-canary.sh.j2`, two changes:
  - The UNVERIFIED alert body gains a line containing the output of `/usr/local/sbin/wg-watchdog.sh --status`. Replace the sentence "This is not a leak. It is the leak check going blind." with wording that stays true in both cases: the jail is intact; the tunnel state is `<status line>`.
  - Fix `http=000000`: curl's `-w` already prints `000` on failure, so drop `|| echo 000` and default an empty result to `000`.
- Modify: `roles/svc_download/tasks/verify.yml`. Move "Verify VPN namespace egress identity" from first to **last**, so a dead tunnel no longer leaves every other svc-download check unmeasured. Add an assert that `wg-watchdog.timer` is active.
- Modify: `tests/validate_wg_watchdog.py`, adding static assertions that:
  - `leak-canary.sh.j2` calls `wg-watchdog.sh --status`
  - the pattern `-w '%{http_code}'` … `|| echo 000` is gone
  - the egress-identity task is the last task in `roles/svc_download/tasks/verify.yml`

**Interfaces:**
- Consumes: `wg-watchdog.sh --status` (Task 1).
- Unit contents:
  - `wg-watchdog.service`: `Type=oneshot`, `TimeoutStartSec=60`, `After=vpn-netns.service`, `EnvironmentFile=/etc/homelab-notify.env`, `ExecStart=/usr/local/sbin/wg-watchdog.sh`.
  - `wg-watchdog.timer`: `OnBootSec=5min`, `OnUnitActiveSec=2min`, `RandomizedDelaySec=15`.

- [ ] **Step 1: Add the static assertions above to the gate, run it, and confirm it FAILS.**
- [ ] **Step 2: Make the file changes listed above.**
- [ ] **Step 3: Run `make validate`.** Expected: all gates pass, including `systemd-analyze` if present, plus `validate_onfailure` and `validate_verify_safety`.
- [ ] **Step 4: Deploy for iteration.** Run `caffeinate -i make dl USE_VAULT_FILE=1`. Then on svc-download, `systemctl start wg-watchdog.service; journalctl -u wg-watchdog -n5` shows the tunnel up, and `/usr/local/sbin/wg-watchdog.sh --status` prints `tunnel up: …`.
- [ ] **Step 5: Commit.**
```bash
git add roles/svc_download/files/wg-watchdog.service roles/svc_download/files/wg-watchdog.timer roles/svc_download/tasks/files.yml roles/svc_download/tasks/apps.yml roles/svc_download/tasks/verify.yml roles/svc_download/templates/leak-canary.sh.j2 tests/validate_wg_watchdog.py <onfailure file>
git commit -m "feat: run the tunnel watchdog every two minutes and name tunnel state in the canary alert"
```

### Task 3: live fault injection (the proof that the repair works)

This is the only test of the real path. The stubs cannot show that pfSense or Mullvad behave as assumed. The injection reproduces the incident's exact shape: packets leave, nothing comes back, and a new source port would get through.

- [ ] **Step 1: Record the baseline.** Note the current `wg show wg0 listen-port` as `P`. `--status` should read `tunnel up`.
- [ ] **Step 2: Inject.** On svc-download, drop return traffic to port `P` only:
  ```bash
  sudo nft 'insert rule inet host_backstop input udp dport P drop comment "wg-watchdog-fault-injection"'
  ```
  Note the start time.
- [ ] **Step 3: Watch.** Run `journalctl -u wg-watchdog -f`. Expected: the first stale run happens about 5–7 minutes in, with a rebind from `P` to a new port. A handshake follows within seconds, and on the next run a `default`-priority "recovered" message arrives in ntfy. Read it back:
  ```bash
  curl -s "http://192.168.1.30:8080/homelab-alerts/json?poll=1&since=30m"
  ```
- [ ] **Step 4: Remove the rule.** Find the handle with `sudo nft -a list chain inet host_backstop input | grep wg-watchdog-fault-injection`, then run `sudo nft delete rule inet host_backstop input handle <H>`. Confirm the grep now returns nothing. The next deploy would also restore the ruleset.
- [ ] **Step 5: Record** in the plan: the measured time from injection to recovery, and the ntfy message as it arrived.

If no handshake follows the rebind, stop. The design assumption is wrong, so do not tune thresholds.

### Task 4: ship Part A
- [ ] **Step 1:** `git status --porcelain` is empty.
- [ ] **Step 2:** `caffeinate -i make deploy-proof TARGET=dl USE_VAULT_FILE=1` reports changed=0. svc-download has no sync trio, so anything else needs explaining.
- [ ] **Step 3:** `caffeinate -i make verify USE_VAULT_FILE=1` is green on all three VMs.
- [ ] **Step 4:** ff-merge to `main`, push, and confirm CI is green using the `gh` recipe in `docs/deployment.md`. Then delete the branch locally and on the remote, and remove the worktree.

---

## Part B — healthchecks.io gaps (branch `fix/healthchecks-required`, off main after Part A)

### Task 5: create the two checks (the user does this in healthchecks.io; the agent waits)

- [ ] **Step 1: (User)** In healthchecks.io, create `homelab-scan` (period 1 day, grace 6 h) and `homelab-tailnet-route` (period 10 min, grace 30 min), as the table in `inventory/group_vars/all_vault.yml.example` gives them. Copy each ping UUID, the last path element of the ping URL.
- [ ] **Step 2: (User)** Run `make vault-edit` and set `vault_hc_ping_scan` and `vault_hc_ping_tailnet_route`.
- [ ] **Step 3: Deploy both hosts.** A vault edit alone changes nothing on the VMs. Run `caffeinate -i make media USE_VAULT_FILE=1` and `caffeinate -i make infra USE_VAULT_FILE=1`.
- [ ] **Step 4: Confirm the keys landed, without printing values.**
  - On svc-media: `sudo grep -c '^HC_PING_TAILNET_ROUTE=.' /etc/homelab-healthchecks.env` returns `1`.
  - On svc-infra: `sudo grep -c '^HC_PING_SCAN=.' /etc/homelab-healthchecks.env` returns `1`.
- [ ] **Step 5: Positive control.**
  - On svc-media, `sudo systemctl start homelab-tailnet-route.service`. The journal no longer says `is not set`, and the healthchecks.io dashboard shows `homelab-tailnet-route` change from **new** to **up**.
  - For scan, either wait for the next nightly run or start `homelab-scan@svcops.service` by hand. It is read-only but slow. `homelab-scan` should change to **up**.

### Task 6: make an unconfigured check fail verify

The existing assert in `roles/service_vm/tasks/verify.yml` rejects *empty* `HC_PING_*` values. It cannot see a key that was left out entirely, which is exactly how both gaps stayed invisible for weeks.

**Files:**
- Modify: `roles/service_vm/defaults/main.yml`: `service_hc_required_keys: []`
- Modify: `inventory/group_vars/all/main.yml`:
  ```yaml
  service_hc_required_keys: >-
    {{ ['HC_PING_HEARTBEAT', 'HC_PING_TAILNET_ROUTE'] if inventory_hostname == media_host
       else ['HC_PING_VERIFY', 'HC_PING_BACKUPS', 'HC_PING_SCAN'] if inventory_hostname == infra_host
       else [] }}
  ```
- Modify: `roles/service_vm/tasks/verify.yml`. After the existing assert, add "Assert every required healthchecks.io key is present". For each key in `service_hc_required_keys`, the rendered file must match `(?m)^KEY=.+$`. The fail message names the missing keys and the vault var to set. Leave `no_log` off and echo nothing from the file, for the same reason the comment on the existing assert gives.
- Create: `tests/validate_hc_required.py` (`GATE_GROUP = "secrets"`). It checks two things:
  - Every key in the estate's lists is one `roles/service_vm/templates/healthchecks.env.j2` can render.
  - Every `HC_PING_[A-Z_]+` referenced by a template under `roles/svc_media`, `roles/svc_infra`, `roles/service_vm` or `roles/tailscale_router` appears in one of the lists, except `HC_PING_PVE`, which belongs to `pve_mon`.

  Its positive control is to fail if the scan finds fewer than 5 distinct keys.

- [ ] **Step 1:** Write the gate. Run it and confirm it FAILS, because the variable is absent.
- [ ] **Step 2:** Add the default, the estate variable and the assert. Run `make validate` and confirm it PASSES.
- [ ] **Step 3: Prove the assert can fail.** Run `caffeinate -i make verify USE_VAULT_FILE=1 ARGS="--limit svc-media -e '{\"service_hc_required_keys\":[\"HC_PING_DOES_NOT_EXIST\"]}'"`. Expected: FAIL, naming `HC_PING_DOES_NOT_EXIST`. Then run without the override and expect PASS. This depends on Task 5 being done; the order is mandatory.
- [ ] **Step 4:** Commit, confirm the tree is clean, run `make deploy-proof` for media and infra (expect the infra sync trio, then a clean rerun), run `make verify`, ff-merge, push, and delete the branch.

---

## Part C — pfSense (the user does this; record the result)

### Task 7: stop pfSense holding stale states across a WAN IP change
- [ ] **Step 1: Did pfSense's own WAN address change at about 01:54?** Check Status > System Logs > System (dhclient / `rc.newwanip`) for 2026-12-07 00:45–02:00.
  - **If yes:** enable *Reset all states if WAN IP Address changes*. On pfSense CE 2.7 this is under System > Advanced > Networking; confirm the location on the installed version.
  - **If no** (pfSense sits behind another NAT and only the upstream IP changed): the setting cannot help, and the Part A watchdog is the only fix. Record that.
- [ ] **Step 2:** Record the setting and the reasoning in `docs/dns-pfsense-caddy.md`, in a small docs commit on its own branch. That file has uncommitted edits on `feat/tailscale-subnet-routers`, so do this after that branch merges to avoid a conflict.

---

## Part D — belongs on `feat/tailscale-subnet-routers`, not here

These touch code that exists only on that branch. Hand them to whoever owns it; do not do them in this worktree.

### Task 8: rebase before any further svc-media deploy
- [ ] **Step 1:** Whoever owns the uncommitted edits to `docs/architecture.md`, `docs/dns-pfsense-caddy.md` and `docs/services.md` on that branch commits them first.
- [ ] **Step 2:** Rebase onto `main`. The current merge-base is `c124481`; main is `268c728`, or later once Parts A and B land. The 268c728 deploy put main's `roles/svc_media/templates/tailnet-route.sh.j2` back on svc-media, so the branch must win cleanly where it moves the check into `roles/tailscale_router`.

### Task 9: the route check blames the router when the internet is down
**Files:** `roles/tailscale_router/templates/tailnet-route.sh.j2` and `tests/validate_tailnet_route.py`.
- [ ] **Step 1: Write the failing case.** In the netmap, `Self.Online` is false and `Health` is non-empty, with a stale view in which self holds the route. Expect exit 1, a `/fail` ping, and output containing `THIS NODE cannot reach Tailscale` and `internet`. It must not say `router … is OFFLINE`.
- [ ] **Step 2: Implement.** Check self's control-plane health before judging the router.
- [ ] **Step 3: Confirm the gate passes, then commit.**

### Task 10: edgar's node key (user, before 2026-12-25)
- [ ] **Step 1:** edgar's key expires on **2027-01-15**. The branch's 21-day expiry check starts failing on 2026-12-25 whenever edgar is primary. In the Tailscale admin console, disable key expiry for edgar, then for svc-media and svc-infra too if they aren't already. Then confirm `tailscale status --json` shows no `KeyExpiry` for them, or the zero time.

### Task 11: why the primary route moved back to svc-media at about 08:09–08:15 (investigation only)
- [ ] **Step 1:** Read tailscaled journals on svc-media (`journalctl -u tailscaled --since '2026-12-07 07:55' --until '08:20'`) and check `PrimaryRoutes` history if any. Decide whether Tailscale fails back on its own, or whether something restarted. Record the answer in the branch's plan. If fail-back is expected behaviour, say so in the route-check's comments.

---

## Part E — small, low priority

### Task 12: which svc-download host process tried DNS at 01:22:48
The drop itself is expected: host-backstop's output chain allows no DNS from the host at all. The only open question is which process tried.
- [ ] **Step 1:** Run `sudo journalctl --since '2026-12-07 01:22:30' --until '01:23:00'` on svc-download and name the process. If it is something the host legitimately needs, file it separately. Otherwise record "expected, blocked by design" here and close.

### Task 13: the Prowlarr API key appears in svc-download's journal
Sonarr logs indexer request URLs, with the `apikey=` parameter, on failure.
- [ ] **Step 1:** Check whether any journal leaves the host (Beszel, Prometheus, a log shipper). If none does, record "accepted: root/adm-readable only" here. If one does, rotate the Prowlarr API key (Prowlarr > Settings > General) and re-sync it to Sonarr and Radarr through Prowlarr's Apps page.

---

## Execution order

1. Part A (Tasks 1–4): this is what prevents a repeat.
2. Part B Task 5 (user), then Task 6.
3. Part C (user), whenever pfSense is convenient.
4. Part D on its own branch before that branch's next deploy. Task 10 has a hard date: 2026-12-25.
5. Part E at any time.
