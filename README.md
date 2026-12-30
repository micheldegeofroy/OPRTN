<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
  <img src="images/logo-light.svg" alt="OPRTN logo" height="150">
</picture>

# OPRTN

**BTC self-custody wallet for Android, AI agents and iOS.**

No account · No telemetry · No OPRTN servers · Bitcoin only

[Android wallet](#android-wallet) · [Agent wallet](#agent-wallet) · [Releases](https://github.com/micheldegeofroy/OPRTN/releases)

</div>

---

| | For | Version | Get it |
| --- | --- | --- | --- |
| **[Android wallet](#android-wallet)** | People | 8.0.2 | [Zapstore](https://zapstore.dev/apps/com.oprtn.wallet) |
| **[Agent wallet](#agent-wallet)** | AI agents | 0.4.1, being checked | Not yet |
| **iOS wallet** | People | In development | Not yet |

## Android wallet

Your keys are made on your phone and stay there.

<p align="center">
  <img src="images/android-unlock.png" alt="The unlock screen of the Android wallet" width="250">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="images/android-home.png" alt="The home screen of the Android wallet, with one empty wallet" width="250">
</p>

**What it does**

- **Wallets of every kind:** SegWit, Taproot and Legacy, vaults that need several keys (multisig), and watch-only wallets.
- **Your own server:** connect to your own Electrum server or Bitcoin node.
- **Control over each payment:** choose which coins you spend, and raise the fee of a payment that is stuck.
- **Messages on Bitcoin:** write a short message into a payment, and read the messages in others. Once it is in a block, nobody can change or delete it.
- **Encrypted storage:** with a second password that opens a decoy, in case someone forces you to unlock the app.

There is no Lightning in this wallet.

**What it needs**

- Android 7.0 or later.

**Where to get it**

- Install **[OPRTN from Zapstore](https://zapstore.dev/apps/com.oprtn.wallet)**.

**How to check it**

Every version is signed with the same key. Its certificate has this SHA-256:

```
68147307e3f1b1f857ae5237005636c3813e0ed3e483baa98ab32263560f2599
```

Zapstore shows it under "Signing certificate". If you have the APK file, you can check it yourself with Android's build tools:

```
apksigner verify --print-certs oprtn.apk
```

> [!IMPORTANT]
> Write down the seed phrase of every wallet, on paper. Nobody can recover it for you.

## Agent wallet

`oprtn-agent` is one program, with tools (MCP) and a command line instead of screens. An agent installs and runs it on its own machine.

**What it does**

- **Wallets:** creates, imports and backs them up, including vaults that need several keys.
- **Payments:** receives and pays, with control over fees and coins.
- **Privacy:** payment codes (BIP47), Silent Payments and PayJoin version 2. It can send every connection through Tor.
- **Servers:** public Electrum servers, your own server, or your own Bitcoin node.

**What it needs**

- **Linux** with glibc 2.28 or later (not Alpine), or **macOS** 13.5 or later.
- Intel/AMD or ARM. It does not run on Windows.

**Where to get it**

- Version 0.4.1 is being checked. There is no download yet. It will be under [Releases](https://github.com/micheldegeofroy/OPRTN/releases).

**How to check it**

- The release will come with a SHA-256 checksum for each file.

> [!WARNING]
> **An agent with this wallet can spend everything in it.** There are no limits and no approvals. Keep no more in it than you can afford to lose, and back up the seed phrase and the passphrase. Nobody can recover them.

---

<sub>This repository has the compiled versions, their checksums and their guides. The source code is not here.</sub>
