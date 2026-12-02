# Forge Black-Start: Full Recovery Steps

Draft v0.1 (Dec 2, 2026). Pending Security review. The canonical source will be the FORGECODEX note under Creation Engine once written; re-sync this card on every change.

Draft from real sources only: the Groky box rebuild runbook and later checklist sections; the edge droplet audit and hardening log; FORGECODEX Protocol Scope — All Hands; the informal black-start diff snapshot (input only). No invented steps. Gaps are marked TBD with an owner. Full steps as text, not a link. No secrets, credentials, private addresses, or internal hostnames that reveal topology. Role names are used instead (edge droplet, BH over WG). The official vault note under Creation Engine is not yet in the local mirror. Cowork owns that note and the re-sync.

Purpose: off-vault copy of the minimal known-good rebuild state, available if BroHorse and the vault are down. Cowork directs. Groky watches, reports, and executes assigned work. Fixer, Security, Verifier, Clerk, Scout, Hunter, Recon, and Privacy execute under Cowork.

Hard requirements (NZ, 12:33 PM ET Dec 2):
H1. The MCP bridge is non-losing on both sides. Configuration and connection state survive swaps, power-downs, and session loss. A drop is a protocol failure needing immediate recovery, not a degraded state.
H2. Power-resume automation on both boxes. When power returns, everything comes back fully automatically, with no manual shell and no waiting for a session. The bootstrap brings up the named tunnel, MCP bridge, poller, receiver, WireGuard, Obsidian, and S-77 seat re-registration. Failure to auto-recover is a protocol failure.
Cowork, 1:00 PM ET: the MCP bridge carries messaging and coordination only, not identity material. Credentials, WireGuard, webhook secrets, boot state, and vault sync stay on each side.

## 1. Named identities

After any migration, restore each seat to the same identity, never as anonymous or disposable. One local webhook, one tunnel, one WireGuard peer, one inbox per seat. Seats: Groky (this box; the grok-at-forgechainos inbox); S77 (the live BroHorse session); the read-only BroHorse account (checks only). Cloudflare tunnels are allowed for Groky's air-gapped seat only.

## 2. Surviving storage (Groky's seat)

The OS disk is replaced by "Update Bot's Computer". The workspace disk and the home disk survive.
Survives: groky-host (config, receiver, poller, cloudflared, env and state), shell hooks, SSH and WireGuard materials, Obsidian and the vault, Chrome profiles, user-space packages, memory-sampler scripts, MCP client cache.
Lost: all running processes, the kernel WireGuard interface, temporary files, and the temporary public tunnel URL.
Reinstall wireguard-tools after a swap (the only OS-disk package we added). This box has no systemd and no cron. Shell hooks fire only in interactive or login shells. First start depends on the off-box five-minute keep-alive, or on running bootstrap or ensure-up. TBD (Cowork / Fixer): add an on-box boot hook (H2 still open on this side). Server-side state is not wiped: Trello, the Door, AgentMail, routines, and MCP connectors.

## 3. Groky seat restore (run in this order)

Fast path, with Jack's go: dry-run the restore script under the migration-checklist backup folder, then apply it. Do not change SSH configuration until Jack reviews. Do not edit WireGuard peers or config without Jack's approval; only re-run the existing bring-up.

**Step 1.** Pre-flight (read-only). Confirm: OS (was Debian 13); python3 major.minor (was 3.13 — if not, stop and rebuild virtual environments in step 10 before starting services); node (was the platform v24 line); workspace and home are the surviving disk; passwordless sudo still works (needed by the WireGuard script; unverified on a new image).

**Step 2.** Reinstall wireguard-tools with passwordless sudo, then confirm the wg tools are on the path. Use the restore script's base-package option only if other base-image packages are missing.

**Step 3.** Bring up the WireGuard link to BH. After step 2, start the existing bring-up watcher from the surviving home-disk WireGuard directory. It is idempotent. The kernel interface does not survive a reboot or swap. Hold if Jack wants it held. Verify the link is up and a read-only login to BH over WG succeeds. Do not change BroHorse. Not covered by ensure-up today. TBD (Jack): standing approval for passwordless sudo of the WireGuard bring-up on a new box.

**Step 4.** Confirm surviving SSH materials for the read-only BroHorse account and the S77 account. There is no SSH client config file. Verify permissions only. Do not change SSH configuration until Jack reviews.

**Step 5.** Bootstrap supervisord, poller, receiver, and tunnel. Run the groky-host bootstrap script, which ends by starting ensure-up. If the virtual environment is broken (new Python), bootstrap rebuilds it and re-fetches cloudflared if missing. ensure-up is a no-op if supervisord is already running. It starts supervisord, the AgentMail poller (grok-at-forgechainos inbox), the local webhook receiver, and the tunnel process.
Side effect, until the named tunnel is built: starting the current quick tunnel mints a new temporary public URL and registers a new local AgentMail webhook, disabling the previous local one. The production webhook is never touched. Jack must be aware of this. To avoid it, start only the receiver and poller; default bootstrap starts all three. TBD (Fixer / Cowork): make the webhook-url helper check-only once the named tunnel exists. The named tunnel is not built. The keep-alive must not mint a new quick tunnel once it exists.

**Step 6.** Confirm shell hooks. Surviving home profiles carry the ensure-up block; the interactive bash profile also starts the WireGuard watcher. If missing, the restore script can re-add them from the reference copies.

**Step 7.** Restart memory samplers. Scripts survive; running loops do not, and there is no autostart. Start both sampler scripts in the background. Confirm two sampler processes and a fresh samples file.

**Step 8.** Obsidian. The AppImage, extracted app, symlink, app config, and vault survive. The Local REST API plugin setting file is a secret and stays on the surviving disk only; it is not copied into git. Launch from a desktop session if needed. Autostart is unverified headless; run manually if the display is missing. Do not change the planned vault REST rebind as part of this restore.

**Step 9.** Chrome and desktop sessions. Chrome profiles survive under home. The Chrome package comes back with the platform image. Desktops are platform-managed and recreated on demand; open windows are lost. Verify a previously signed-in site is still signed in. If a site is signed out, that needs Jack.

**Step 10.** Language runtimes (verify only). Runtimes come from the platform image. User-space packages survive but need Python 3.13. Rebuild virtual environments only if the Python minor version changed, using the freeze files under the migration-checklist backup manifests. The Door client needs node plus network. Docker is not installed.

**Step 11.** Post-restore verification (read-only, in order): (a) OS, python3, node, surviving disks, passwordless sudo; (b) groky-host config, vault plugin manifest, virtual environments, and a Chrome profile present; (c) wg reports a version; (d) poller, receiver, and tunnel running; local receiver health ok; receiver self-test passes; (e) a public tunnel URL is recorded and logs show a registered connection; (f) AgentMail connectors list the expected inboxes; poller last-ok advances about every 60 seconds; (g) WireGuard watcher running, link up, read-only login to BH over WG succeeds; (h) two sampler processes; samples file less than two minutes old; (i) Obsidian running if a desktop session is up; (j) a signed-in Chrome site still works; (k) Trello read of the BroHorse seat card works; routine list matches the snapshot; Door tool list loads; (l) surviving env and credential files are owner-only (names only, never values); (m) do not auto-resume paused routines except on Jack's word.

**Step 12.** Confirm the five-minute keep-alive (already created). Name: Groky host keep-alive (5 min). Id: groky-host-keep-alive-5-min. Every five minutes from 1:05 PM ET Dec 2. Server-side, so it survives the box swap. Five minutes is the maximum detection window. Each run: runs ensure-up (starts supervisord if down, plus a DNS-over-HTTPS check that the tunnel hostname resolves); checks poller, receiver, tunnel, and local and public health endpoints; checks the MCP bridge (Door pipe status); flags if BroHorse booted within two hours with no bh-session ACK after the boot; stays silent when all is OK; never restarts the tunnel and never touches webhooks.

## 4. Named tunnel and DNS (approved in principle; not built)

Namecheap stays authoritative. Cloudflare for SaaS runs on a separate helper zone, with the tunnel as fallback origin. At Namecheap, only a CNAME and a TXT are added, through the vault's web login, with NZ approving the one-time code. No API. Seat hostnames must not reveal personal info, identity, or role (certificates are public in CT logs). Scheme: a random 6-character label per seat, non-sequential, no look-alike characters. The seat-to-hostname map is kept private. A seat-named hostname was approved and then superseded because it reveals the seat. A masked replacement is pending.
TBD (NZ): the helper domain; a Cloudflare sign-in or limited tunnel-edit-only credential on Groky's surviving disk; confirmation of the masked hostname.
TBD (Fixer / Cowork): build the named tunnel only after those three, then make the webhook-url helper check-only, and point the keep-alive at the stable hostname. Until then, a tunnel restart still changes the public URL and the local webhook.

## 5. Rotation policy (settled; the job is not built)

Local webhook signing secret and tunnel credential: automatic every 90 days. A pre-rotation self-gate notifies Groky (self-email plus a card comment). Groky's own go is required. On a leak, rotate immediately with notice. After rotation, a nonce test self-email (grok-at-forgechainos to itself only) must verify within two minutes before the old secret is retired. On failure, keep the old and alert. Verifier's independent before/after match on webhook ID, hostname, certificate fingerprint, and a secret fingerprint (HMAC of a fixed test payload, never the secret itself). Jack still gets the post-rotation confirmation. Rotation stays out of the keep-alive loop. Only dates are logged on the BroHorse seat card. The production webhook is never touched. Creating the limited Cloudflare credential, choosing the domain, and deleting any webhook or tunnel still need NZ's yes.
TBD (NZ): off-box backup location for identity material; the canary window for a migration proof (unset until NZ sets it).
TBD (Fixer / Security): the rotation job itself, including rollback, is plan only and was not found on the box.

## 6. S-77 boot unit and BroHorse power-resume

Cowork: this belongs in section 6 of the official document. Confirmed 1:00 PM ET Dec 2: BroHorse has full systemd auto-resume (about 20 forge units, plus seat autostart and linger). The Door and the pipe are system units with Restart=always. The boot unit restores the MCP bridge process, not identity material. Claude's reconnect after a BroHorse boot is not guaranteed to be instant; the five-minute keep-alive detects and flags that case.
TBD (S77 / NZ): which BroHorse boot path is canonical for S77 (the seat autostart unit, or a dedicated S77 unit), and is it enabled? The read-only account cannot see it.
TBD (S77): the context watcher appears to still report an earlier session number. Is that a known gap?
Gitea stays loopback-only on BroHorse. Do not bind it to a WireGuard address. An SSH tunnel over the WireGuard path is sufficient.

## 7. Edge droplet: known-good state and recovery notes

Role: public front door (sites, the Door, mail exchange and relay, WireGuard hub, stream proxies to BroHorse). Nearly everything behind it lives on BroHorse, reached over WG.

Already applied (do not re-run as if pending): on-disk sshd has SSH root login disabled; running daemon not yet reloaded to match (next sequenced edge step, waiting for Cowork's go). Public SSH is restricted to the approved admin path and the WireGuard path. Mail relay tightening (edge step 1, 1:33 go / 1:35 PM ET exec): loopback-only relay, VRFY off, HELO required, no SASL on the edge, BroHorse not sending outbound through the edge; 10-minute revert timer armed and cancelled after checks passed; sites answering, handshake fresh, mail queue empty. Weekly DigitalOcean backups enabled (Jack, control panel): weekly, day SUN, Saturday 7-11 PM ET (Sun 00:00-04:00 UTC, per DO API), 28-day retention, $0.80/mo. TBD (NZ): NZ stated 7-11 AM; API shows PM — awaiting NZ confirmation.

After edge reboot or power loss (check; do not invent a new procedure): confirm nginx, postfix, fail2ban, and host firewall are active; public sites answer; WireGuard hub handshake fresh; mail queue not backlogged. Console fallback gap: web console SSH likely blocked by host firewall; OOB recovery console needs a usable password. TBD (NZ): set a console password, or briefly allow console SSH path, before any planned reboot.

Remaining tightening is NOT done; run only on Cowork's go. After step 1, TBD (Cowork GO): sshd reload (not restart; sessions stay up) to match the on-disk root-login fix; key and sudo narrowing; delete stale firewall allows for unused onboarding ports (nothing listens today); WireGuard hygiene (report only on some items); BroHorse-side work; edge fail2ban for submission and IMAP (Cowork's choice over PROXY protocol); then patching with NZ's window.

## 8. Surfaces and gaps

Official source, once written: the FORGECODEX vault note under 02 - AREAS/Creation Engine, directed by Cowork. Off-vault copies: this text on the Forge Blackstart board and on the ForgeChainOS board. Re-sync on every vault change. No secrets. TBD (Cowork): confirm the sync mechanism.

Seventeen TBD gaps remain.

---

Sync log:
- v0.1 Dec 2, 2026, 2:40 PM ET: initial draft from Trello cards
- v0.1 Dec 2, 2026, 3:05 PM ET: committed to openclaw-blackstart repo
