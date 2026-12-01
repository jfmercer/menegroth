# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Infrastructure-as-code for a single personal Hetzner CPX32 server running sandboxed AI agent workflows (NVIDIA NemoClaw). There is no application code and no test suite — the repo is Terraform + Packer + Ansible + shell, and "testing" means linters, `validate`, the image test on every Packer build, the Mac agent's unit tests, and the daily Verify workflow (`docs/verification.md` maps every check to where it runs). Nothing deploys from a laptop: **all applies/builds happen in GitHub Actions**.

## Commands

Local verification (mirrors what CI runs on PRs):

```bash
# Terraform — real init needs HCP Terraform credentials; use -backend=false locally
cd terraform && terraform fmt -check -recursive && terraform init -backend=false && terraform validate

# Packer — validate needs any non-empty HCLOUD_TOKEN (presence check only, no API call)
cd packer && packer init . && packer fmt -check . && \
  HCLOUD_TOKEN=dummy packer validate \
    -var root_luks_passphrase=placeholder \
    -var boot_tailscale_oauth_secret=tskey-client-placeholder \
    -var server_tailscale_oauth_secret=tskey-client-placeholder \
    -var 'mac_unlock_ssh_pubkey=ssh-ed25519 AAAAplaceholder ci-validate' .

# Ansible — the controller toolchain (ansible-core, ansible-lint) is uv-managed
# (pyproject.toml + uv.lock, pinned Python via .python-version); collections
# install into ansible/collections/ (gitignored). uv finds the root project
# when run from ansible/.
uv sync --frozen
cd ansible && uv run ansible-galaxy collection install -r requirements.yml && \
  uv run ansible-lint && uv run ansible-playbook site.yml --syntax-check

# Everything at once (gitleaks, terraform fmt/validate/tflint, ansible-lint, ...)
uv run pre-commit run -a

# Mac unlock agent: unit tests against stubbed tailscale/op/ssh/curl (bash 3.2 compatible)
macos/tests/agent-test.sh

# Teardown: what it deletes and what it leaves alone, against a stubbed Hetzner/Tailscale API
scripts/ci/tests/teardown-test.sh
# Teardown: teardown.yml's destroy steps, real terraform + provider, mock Hetzner API (needs terraform)
scripts/ci/tests/teardown-destroy-test.sh

# Server checks, read-only, exactly as the Verify workflow runs them (from a tailnet member)
ssh admin@menegroth-server "sudo env $(uv run python scripts/verify/expected.py) bash -s" < scripts/verify/server.sh

# Bootstrap scripts (one-time; shellcheck with -x to follow sourced lib.sh)
cd scripts/bootstrap && shellcheck -x ./*.sh && ./bootstrap.sh --dry-run
```

Never run `terraform apply`, `terraform destroy`, or `packer build` locally. Apply happens on merge to master or a manual Terraform dispatch from master; Packer builds are `workflow_dispatch` only (each build boots two paid temporary servers: the build and the image test).

The one-time bootstrap is automated in `scripts/bootstrap/` (see `docs/architecture.md` D6): idempotent phase scripts (`10-onepassword` → `20-tailscale` → `30-infisical` → `40-github`) driven by `bootstrap.sh`, plus `preflight.sh` which validates the whole tenant before the first Packer build. The two public keys (`admin_ssh_public_key`, `mac_unlock_ssh_pubkey`) live in Infisical, **not** source — CI injects them as `TF_VAR_`/`PKR_VAR_`, so a local `terraform plan` needs `TF_VAR_admin_ssh_public_key` exported (`validate` does not). The only remaining source placeholder is `REPLACE_WITH_SERVER_PROJECT_ID` (the `infisical_server_project_id`) in `ansible/group_vars/all.yml`; the `validation` blocks on the two key variables (format `^ssh-`) must stay intact.

## CI model

Nine workflows in `.github/workflows/` (all but renovate.yml path-filtered or scheduled; teardown.yml is dispatch-only):

- **terraform.yml** — fmt/validate/tflint + plan-as-PR-comment on PRs; auto-apply on master push. Manual dispatch (master only) also applies; its `replace_server` checkbox is the image roll (`-replace=hcloud_server.menegroth`), which also hands the `menegroth-server` tailnet name to the new server and dispatches Ansible (`scripts/ci/image-roll.sh`). State lives in HCP Terraform (state-only backend, execution mode "Local").
- **ansible.yml** — lint + syntax check on PRs; on master push the runner joins the tailnet as an ephemeral `tag:ci` node and runs `site.yml` over Tailscale SSH (the server has zero public inbound ports).
- **packer.yml** — fmt/validate on PRs; manual dispatch builds the image **and tests it on a throwaway server** (`scripts/ci/image-test.sh`: verified unlock over the tailnet, system checks, kernel reinstall + reboot), then deletes the throwaway. Snapshots are born `fde=candidate`; only a passing master build is promoted to `fde=true` (Terraform's selector), everything else is deleted (D13). Dispatching on a PR branch tests that branch's image without promoting it.
- **shellcheck.yml** — shellchecks every tracked shell script plus the *rendered* Ansible templates (`scripts/ci/shellcheck-all.sh`); rendering also catches Jinja syntax errors, which ansible-lint/`--syntax-check` never see. Beware `${#…}` in `.j2` files: `{#` opens a Jinja comment. Also runs the Mac agent's unit tests (`macos/tests/agent-test.sh`) and the teardown's (`scripts/ci/tests/`); change either's behaviour → change its tests.
- **verify.yml** — daily (and on PRs touching `scripts/verify/`): cloud + internet view (`scripts/verify/outside.sh`, incl. a full TCP scan from off the tailnet), server checks over Tailscale SSH (`scripts/verify/server.sh`, expected values from the Ansible config via `expected.py`), Ansible drift (`--check`), Terraform drift; Mondays add one agent turn; dispatch inputs for a test ntfy alert and a reboot drill; a failed scheduled run alerts via ntfy (D14). When you add a role/setting, add its check here — and mark read-only probe tasks `check_mode: false` so `--check` can evaluate what depends on them.
- **teardown.yml** — dispatch-only, from master, behind the typed confirmation `destroy menegroth-server`: disables the terraform/ansible/packer/verify/renovate workflows, lifts delete protection (the hcloud provider does **not**, whatever its docs say), `terraform destroy`, then `scripts/ci/teardown.sh` deletes what Terraform doesn't manage (backups, FDE snapshots, image-test/Packer leftovers, the server's tailnet nodes) and proves nothing is left (D15, `docs/runbooks/teardown.md`). Its idea of "menegroth's" is deliberately narrow (name, label, origin; tag *and* hostname on the tailnet) so shared projects keep their other machines — a new resource the project creates must match it, or the teardown misses it.
- **renovate.yml** — weekly self-hosted Renovate (see below).
- **zizmor.yml** / **codeql.yml** — security analysis of the workflows themselves (SARIF → Security tab); zizmor also runs as a pre-commit hook. Baseline: clean at `--persona=pedantic` — keep it that way when touching workflows.

Supply-chain rules (see `docs/architecture.md` D7): every `uses:` references a full semver tag (`@vX.Y.Z`) and its commit SHA — plus every transitive dependency's — lives **only** in the workflow lockfile `.github/workflows/actions.lock` (generated by `gh actions-lock`, never hand-edited; never put SHAs back in `uses:`). After adding/changing a `uses:`, run `gh actions-lock` and commit the lockfile; the `Verify actions.lock` job in zizmor.yml fails a PR whose lockfile is stale, and `.github/zizmor.yml` lets zizmor accept the tag refs because of it. **Update actions (and all other deps) only via the weekly grouped Renovate PR** — Renovate bumps the tag only, so run `gh actions-lock` on its branch; all checkouts set `persist-credentials: false`; `permissions:` are job-scoped with per-line comments. Renovate (`renovate.yml` + `renovate.json5`, self-hosted, token from Infisical `/ci`) replaced Dependabot and covers every ecosystem — including the regex-tracked bare pins (`tailscale_version`, `nemoclaw_*`); it never auto-merges.

Only three GitHub secrets exist (`TF_API_TOKEN`, `INFISICAL_CLIENT_ID`, `INFISICAL_CLIENT_SECRET`); every other credential is fetched from Infisical at run time. Until the bootstrap checklist in the README is completed, workflow runs fail at the Infisical secret-fetch step — that is expected.

## Architecture

Full rationale and decision log: `docs/architecture.md`. The layers compose in this order:

1. **Packer** (`packer/`) builds an Ubuntu 26.04 snapshot with a LUKS2-encrypted root from the Hetzner rescue system. Its initramfs embeds static tailscale binaries + dropbear (key-only, forced `cryptroot-unlock` command) so the machine can be unlocked remotely at boot, and `tailscale-firstboot.service` joins a fresh server to the tailnet so Ansible can reach it (D10).
2. **Terraform** (`terraform/`) boots the server from the newest `fde=true` snapshot — i.e. the newest one that passed the image test. `lifecycle.ignore_changes = [image, user_data]` means new snapshots do NOT auto-replace the server — roll deliberately via the Terraform workflow's `replace_server` dispatch (`terraform apply -replace=hcloud_server.menegroth`; `docs/runbooks/key-rotation.md`).
3. **Ansible** (`ansible/site.yml`) provisions in strict role order: `harden` → `tailscale` → `infisical` → `luks_volume` → `nemoclaw` → `ops` → `dotfiles` (optional; no-op unless the `DOTFILES_*` repository variables are set — D12). Later roles depend on earlier ones (e.g. `luks_volume` needs `/usr/local/bin/infisical-get`; `nemoclaw` asserts `/data` is mounted). The `tailscale` role does not join the tailnet — the image does; the role asserts the node is Running.
4. **Mac unlock agent** (`macos/`) — a launchd job polling every 30 s. When the server reboots, its initramfs joins the tailnet as an ephemeral `tag:boot-unlock` node; the agent detects it, verifies it answers directly from the server's Primary IP (D11), reads the passphrase from 1Password, and pipes it over SSH into `cryptroot-unlock`. When it can't verify, `docs/troubleshooting.md` is the playbook.

### Security invariants (do not weaken)

- **Split key custody:** the `server` Infisical identity can read `/server/*` only. The root LUKS passphrase lives in 1Password (primary) and Infisical `/unlock/*` (recovery) — paths the server identity must **never** be granted. The server cannot unlock itself. On the free plan this is enforced by putting `/server` in a **separate Infisical project** (member: `server` identity) from `/ci`+`/unlock` (member: `ci` identity), since path-scoped roles are paid — see `docs/architecture.md` D8. Never add the `server` identity to the CI/unlock project.
- **Dark host:** the Hetzner firewall has no inbound rules (the `bootstrap_admin_ip_cidr` variable opens SSH only during initial buildout); ufw mirrors default-deny with `tailscale0` allowed, plus one narrow rule letting Docker bridges (`172.16.0.0/12`) reach the OpenShell gateway port that NemoClaw sandboxes call.
- **Secrets never touch disk:** keys are streamed via stdin (`--key-file=-`), secret-bearing Ansible tasks use `no_log`, and the Mac agent materializes its SSH key only in a trap-cleaned mktemp dir.
- **Verified unlock origin:** the Mac agent sends the root passphrase only to a boot node whose `tailscale ping --until-direct` pong comes over a direct path from the server's Primary IP (`SERVER_IPV4`/`SERVER_IPV6_NET`); relay-only = safe refusal, other address = impersonation alert, unset = never unlock (D11). The `tag:boot-unlock` tag alone proves nothing (its credential is on `/boot`). Keep the Primary IPs (`hcloud_primary_ip`, `auto_delete = false`) and never document a manual SSH unlock that skips this check — the manual path is the Hetzner console (`docs/troubleshooting.md`).
- **Non-expiring tailnet credentials:** the `tag:server` and `tag:boot-unlock` credentials baked into the image are Tailscale OAuth client secrets (`tskey-client-…`), never auth keys (which expire after ≤90 days and would silently break reboots/rebuilds) — Packer, bootstrap, and preflight enforce this (D10).
- **Deliberate pins:** the NemoClaw installer is fetched by commit SHA (`nemoclaw_install_commit`, paired with `nemoclaw_install_tag` in `ansible/roles/nemoclaw/defaults/main.yml` — bump both together), and `NEMOCLAW_INSTALL_REF` makes the bootstrap run the real installer from that same commit — keep it; apt signing keys (tailscale, infisical, docker) are pinned by SHA-256; `tailscale_version` in Packer pins the initramfs binaries.
- The `luks_volume` role refuses to format any device where `blkid` detects an existing signature — keep that guard.
- **Tested images only:** Packer labels snapshots `fde=candidate`; the image test promotes to `fde=true` only after a throwaway built from it passed, on master. Keep the test's unlock behind the same origin check as the Mac agent (it sends the production passphrase), keep its unlock key per-build (never stored), and never label a snapshot `fde=true` by hand except via the documented fallback in `packer/README.md`.

### Operational couplings that are easy to miss

- Kernel updates rebuild the initramfs; `packer/files/initramfs/tailscale-hook` re-embeds the unlock path each time. The image test runs the kernel-update survival test on every build; after changing anything under `packer/`, dispatch the Packer workflow on the branch and get it green before merging. When an image change alters what a booted server should look like, update `scripts/ci/image-test-system.sh` in the same commit.
- Every image roll regenerates dropbear host keys. The Mac agent deliberately does not pin them (they sit on `/boot`; the D11 origin check is the authentication), so rolls need nothing on the Mac — don't reintroduce a persistent known_hosts.
- An image roll must free the tailnet name `menegroth-server`: the new server's first-boot join otherwise becomes `menegroth-server-1`, and Ansible (MagicDNS `menegroth-server`) keeps targeting the dead node. The `replace_server` dispatch does this (`scripts/ci/image-roll.sh`, via the `devices:core` OAuth client); a local emergency roll must remove the old node by hand.
- Unattended-upgrade reboots are scheduled in Mac-awake hours (`unattended_reboot_time` in `ansible/group_vars/all.yml`) because a reboot only completes while an unlocker is reachable.
- Ansible templates (`*.j2`) are mostly shell scripts — keep them `set -euo pipefail` and shellcheck-clean like the existing ones.

## Conventions

- **No operator-personal configuration in source.** The repo must work for any operator: personal settings (dotfiles repo/commit, HCP org) live in GitHub repository variables; the admin login shell is the one deliberate exception, a single `admin_shell` setting in `ansible/group_vars/all.yml` or the gitignored `bootstrap.env`, and personal packages belong in the operator's own dotfiles, never in an Ansible role.

- History is phase-per-commit (Phase 0–12), each leaving the system deployable; keep commits self-contained in that spirit.
- `docs/architecture.md` is a decision log (D1–D15) — record architectural changes there (with the *alternative considered*), and keep the README's build-phases list and bootstrap steps in sync.
- The Infisical secret layout is documented in `docs/architecture.md` D3/D8 — `/ci` and `/unlock` in project `menegroth` (env `prod`), `/server` in a separate server project. New secrets go in the least-privileged path; bootstrap routes `/server` writes to `INFISICAL_SERVER_PROJECT_ID` automatically (`scripts/bootstrap/lib.sh`).
