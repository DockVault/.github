<p align="center">
  <a href="https://dockvault.io"><img src="assets/banner.svg" width="100%" alt="DockVault. Encrypted file vaults for teams. Hosted by us, or run by you."></a>
</p>

<p align="center">
  <a href="https://dockvault.io"><img src="assets/badge-website.svg" height="28" alt="Website: dockvault.io"></a>
  <a href="https://vault.dockvault.io"><img src="assets/badge-docs.svg" height="28" alt="Documentation: vault.dockvault.io"></a>
  <a href="https://github.com/DockVault/vault"><img src="assets/badge-vault.svg" height="28" alt="Vault source code, AGPL-3.0"></a><br>
  <a href="https://github.com/DockVault/desktop"><img src="assets/badge-desktop.svg" height="28" alt="DockVault Desktop, preview"></a>
  <a href="https://github.com/DockVault/vault/blob/main/.github/SECURITY.md"><img src="assets/badge-security.svg" height="28" alt="Security policy"></a>
  <a href="https://github.com/DockVault/vault/releases/latest"><img src="assets/badge-release.svg" height="28" alt="Latest vault release"></a>
</p>

<p align="center">
  <a href="#what-dockvault-is"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-what-dark.svg"><img src="assets/nav-what-light.svg" width="158" height="40" alt="What it is"></picture></a>
  <a href="#why-trust-it"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-trust-dark.svg"><img src="assets/nav-trust-light.svg" width="158" height="40" alt="Why trust it"></picture></a>
  <a href="#get-started"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-start-dark.svg"><img src="assets/nav-start-light.svg" width="158" height="40" alt="Get started"></picture></a>
  <a href="#open-source-and-contributing"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-contribute-dark.svg"><img src="assets/nav-contribute-light.svg" width="158" height="40" alt="Contribute"></picture></a>
</p>

## What DockVault is

DockVault is an encrypted file vault for teams. People work in the browser and machines use SFTP, both on the same storage under the same memberships, permissions and quotas. Files are sealed with AES-256-GCM as they arrive, and a vault can be made zero-knowledge, so its files are encrypted and decrypted in the browser instead. The vault is open source under AGPL-3.0: run it on your own hardware, or let us run the same application for you as DockVault Cloud.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/parts-dark.svg">
  <img src="assets/parts-light.svg" width="100%" alt="The four parts of DockVault. The vault: open source under AGPL-3.0, web UI and SFTP on the same storage, standard and zero-knowledge vaults. DockVault Cloud: we run it in Azure West Europe, with upgrades and encrypted snapshots. Self-hosted: one image with PostgreSQL and Redis, and dockvault.py for setup, backup and update. DockVault Desktop, a preview: your vault in a desktop window, with two-way folder sync for standard vaults.">
</picture>

<!-- Optional illustration (see NOTES.md). Drop the file in assets/ and remove the comment markers.
<p align="center"><img src="assets/vault-illustration.png" width="100%" alt=""></p>
-->

<details>
<summary><strong>What the vault does</strong></summary>

- **Web UI and SFTP** over the same storage, with SSH keys or passwords per account
- **Standard vaults**, decrypted on the server per authorised request, so previews and SFTP work; **zero-knowledge vaults**, whose keys stay in the browser
- **Temporary credentials**, time-boxed and scoped to a vault, a capability, a folder or a single file, revocable on the spot
- **Groups, roles and quotas**, with storage limits for the deployment, each account and each vault
- **Activity and audit log**: sign-ins, shares, credential events, transfers and refused requests, each with actor, target, address and time
- **Passkeys and single sign-on** through OpenID Connect providers
- **One image** with PostgreSQL and Redis as Compose services: no external services, no telemetry

</details>

## Why trust it

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/release-path-dark.svg">
  <img src="assets/release-path-light.svg" width="100%" alt="How a vault release is made. 1, tested commit: the release is built from the commit the tests passed on. 2, scanned image: scanned before it is pushed, and an unreviewed High or Critical finding stops it. 3, attested digest: signed build provenance and SBOMs bound to the image digest. 4, published release: the vX.Y.Z tag never changes, and the SBOMs, upgrade.json and any VEX are attached.">
</picture>

- **Open source.** The vault and the desktop app are AGPL-3.0: read the code behind every claim here, or build the image yourself.
- **Encrypted at rest.** AES-256-GCM with a key per file, names and MIME types included; zero-knowledge vaults decrypt only in the browser.
- **Releases you can check.** Built from the tested commit, scanned before push, with signed provenance and SBOMs attested to the image digest.
- **Upgrades that say what they do.** The [upgrade matrix](https://github.com/DockVault/vault/blob/main/docs/upgrade-matrix.json) declares every hop and every fixed advisory, and `dockvault.py update` reads it first.
- **No telemetry.** The update check is off by default and, when on, sends no identifier, account data or version.

The limits are written down as plainly: [what DockVault does not claim](https://dockvault.io/security).

<details>
<summary><strong>What each release carries</strong></summary>

| Artefact | What it is |
| --- | --- |
| `ghcr.io/dockvault/vault:vX.Y.Z` | The image, for `linux/amd64` and `linux/arm64`. A version tag never changes; `:vX.Y` moves to each patch of its line, and `:latest` names the highest version released. |
| SPDX SBOMs, `amd64` and `arm64` | One per architecture, each also attested to the image digest |
| OpenVEX statements | The reviewed exceptions, attached when the release has any |
| `upgrade.json` | The upgrade matrix: what each hop involves and which releases have known advisories |

How the images are built and checked: [supply-chain controls](https://github.com/DockVault/vault/blob/main/docs/supply-chain-controls.md).

</details>

## Get started

**Run it yourself.** On a Linux host with Docker and Python 3:

```bash
git clone https://github.com/DockVault/vault.git
cd vault
sudo python3 dockvault.py setup
```

Setup writes `.env` with fresh secrets, provisions the TLS certificate and starts the HTTPS-only stack; on Windows with Docker Desktop, run `python dockvault.py setup`. Then back up `ENCRYPTION_KEY` off the host: without it, the stored files cannot be recovered. [Quickstart](https://vault.dockvault.io/docs/get-started/quickstart) · [README](https://github.com/DockVault/vault#readme)

**Let us run it.** DockVault Cloud runs the same application in Azure West Europe: we look after the servers, roll out upgrades and take encrypted off-site snapshots you can restore from the portal. It is free while it is in beta. [Start at dockvault.io](https://dockvault.io)

<details>
<summary><strong>Who carries what</strong></summary>

| | DockVault Cloud | Self-hosted |
| --- | --- | --- |
| Application | Same open source vault | Same open source vault |
| Servers, PostgreSQL and Redis | Managed by us | Yours |
| Backups | Encrypted off-site snapshots, restorable from the portal | Your responsibility |
| Version upgrades | Rolled out by us | Your responsibility |
| Encryption key custody | Managed by us | Yours alone |
| Cost | Free during the beta | None, AGPL-3.0 |

</details>

## Open source and contributing

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/report-dark.svg">
  <img src="assets/report-light.svg" width="100%" alt="What happens to a vulnerability report. Report it privately in the Security tab. It is acknowledged within 5 business days and assessed within 10, with a CVSS v4 score. Critical and High findings are fixed within 30 days, Medium within 90. The fix is published as an advisory in the upgrade matrix.">
</picture>

- **Found a vulnerability?** Report it privately: the vault repository's Security tab, then [Report a vulnerability](https://github.com/DockVault/vault/security/advisories/new). Please do not open a public issue, pull request or discussion for it. The [security policy](https://github.com/DockVault/vault/blob/main/.github/SECURITY.md) has the response times and the supported release lines, and reporters are credited in the release notes unless they ask not to be.
- **Bugs and feature requests** that are not sensitive go to the [issue tracker](https://github.com/DockVault/vault/issues).
- **Changing the code.** Both repositories are AGPL-3.0: if you run a modified vault as a network service, you must make the modified source available to its users. The test suite and its lanes are described in [tests/README.md](https://github.com/DockVault/vault/blob/main/tests/README.md).

<br>

<p align="center"><img src="assets/divider.svg" width="100%" alt=""></p>

<p align="center">
  <a href="https://dockvault.io"><img src="assets/logo-mark.png" width="44" alt="DockVault"></a><br>
  <sub><a href="https://dockvault.io">dockvault.io</a> · <a href="https://vault.dockvault.io">Documentation</a> · <a href="https://github.com/DockVault/vault">Source</a> · Vault application released under AGPL-3.0</sub>
</p>
