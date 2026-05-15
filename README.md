<div align="center">
  <img src="https://raw.githubusercontent.com/haveno-flow/haveno-flow/master/desktop/src/main/resources/images/logo_splash_light_mode.png" alt="HavenoFlow" width="400">

  [![Build Status](https://img.shields.io/github/actions/workflow/status/haveno-flow/haveno-flow/build.yml?branch=master)](https://github.com/haveno-flow/haveno-flow/actions)
</div>

## What is HavenoFlow?

HavenoFlow is a peer-to-peer exchange for trading Monero with other cryptocurrencies. No account, no custodian, no token — just trade.

- **Private:** All communication is routed through Tor.
- **Peer-to-peer:** Trades happen directly between users. There is no central authority.
- **Non-custodial:** Funds are secured by Monero's native 2-of-3 multisig. No one else ever holds your money.

## Download

Download the latest release for your platform at [havenoflow.com](https://havenoflow.com/#download) or from the [GitHub releases page](https://github.com/haveno-flow/haveno-flow/releases).

| Platform | Format |
|---|---|
| Linux | `.deb`, `.rpm`, `.AppImage`, `.flatpak` |
| macOS | `.dmg` |
| Windows | `.exe` |

## Verifying Downloads

Each release includes a signed hashes file. To verify your download:

```bash
# Import the HavenoFlow release key
gpg --import https://havenoflow.com/havenoflow.asc

# Verify the hashes file
gpg --verify vVERSION-flow.hashes.sig vVERSION-flow.hashes

# Check your download
sha256sum -c vVERSION-flow.hashes --ignore-missing
```

## Source

HavenoFlow is a fork of [Haveno](https://github.com/haveno-dex/haveno), which is itself a fork of [Bisq](https://github.com/bisq-network/bisq). It is free and open source software licensed under AGPL-3.0.

## GitHub

[github.com/haveno-flow](https://github.com/haveno-flow)

## Matrix

Join the community on Matrix for questions, discussion, and updates.

[#general:havenoflow.com](https://matrix.to/#/#general:havenoflow.com)
