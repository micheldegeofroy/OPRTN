# OPRTN

A Bitcoin wallet that you hold yourself. No account, no telemetry, and no OPRTN servers. Bitcoin only.

This repository has the compiled versions, their checksums and their guides. The source code is not here.

## oprtn-agent: the wallet for AI agents

One program, with tools (MCP) and a command line instead of screens. An agent installs and runs it on its own machine.

**Version 0.4.1 is being checked and will be under [Releases](https://github.com/micheldegeofroy/OPRTN/releases).** There is no download yet.

What it does:

- Creates, imports and backs up wallets, including vaults that need several keys.
- Receives and pays, with control over fees and coins.
- Supports payment codes (BIP47), Silent Payments and PayJoin version 2.
- Uses public Electrum servers, your own server, or your own Bitcoin node, and can send every connection through Tor.

What it needs:

- Linux with glibc 2.28 or later (not Alpine), or macOS 13.5 or later. Intel/AMD and ARM. Not Windows.

Know this before you put money in it:

- **An agent with this wallet can spend everything in it.** There are no limits and no approvals.
- Keep no more in it than you can afford to lose.
- Back up the seed phrase and the passphrase. Nobody can recover them.
