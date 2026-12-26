<div align="center">

# CBSCode agent

**The part of CBSCode that runs on your own Linux machine.**

[Website](https://cbscode.com) · [Documentation](https://cbscode.com/docs/) · [Release notes](https://cbscode.com/changelog/) · [Security & data](https://cbscode.com/security/) · [Report a problem](https://github.com/cbs-code/cbscode-agent/issues/new/choose)

</div>

CBSCode gives you AI coding agents, called **lanes**, that work on your real repositories. You tell them what you need, follow their work, and approve the risky steps in one web panel. The CBSCode agent is the program that runs those lanes on your own computer or server, next to your code and your keys.

This page is for downloads, help, and reports. It doesn't hold the agent's source code: CBSCode is proprietary software ([license](#license)).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/chief-dark.webp">
    <img alt="The CBSCode panel: a chat with the Chief lane, which answers a request for a new system with a plan for four lanes and a question." src="docs/images/chief-light.webp" width="900">
  </picture>
  <br><sub>A chat with the Chief lane in the panel. The company is an example.</sub>
</p>

**On a Mac or a Windows PC?** CBSCode is an app there: [CBSCode for Mac](https://github.com/cbs-code/cbscode-agent-macos) · [CBSCode for Windows](https://github.com/cbs-code/cbscode-agent-windows)

## What the agent does on your machine

- **It runs your lanes** in containers that it starts from a signed image, and larger jobs in parallel beside them.
- **It connects out.** You don't open an inbound port, and nothing on the internet connects to it. The agent and CBSCode authenticate each other with certificates.
- **It decides what a lane may do.** Every step of a lane is checked on your machine before it runs. Risky steps wait for your approval, and a high-risk step needs a signature that your machine checks itself.
- **It keeps your secrets.** Keys, tokens, and passwords stay in a vault on the machine. Lanes use them without seeing them.
- **It limits the lanes' network** with a firewall of its own, and lets each lane write only inside its own folders.
- **It isn't root.** The agent runs as the user `cbscode`. A few small helpers run as root, each for one job, such as applying the firewall and installing signed updates. The agent starts lanes through Docker, and access to Docker is equivalent to root, so use a machine meant for this work.

Every one of these protections has a limit. They're listed on [Security & data](https://cbscode.com/security/).

## What leaves the machine

| Leaves the machine | Stays on the machine |
|---|---|
| **Lane chat, in full**: messages, tool calls, and their output, including code that appears in them. We store it for your plan's retention period | **Your vault.** A secret you type into the panel is sealed in your browser for that machine, and we can't open it |
| **The status and a short summary** of each larger job | **The details of those jobs**, step by step |
| **The machine's status**: system checks, versions, updates | **Your repositories.** We hold no copy unless you keep them in CBSCode Git or on a CBSCode cloud machine |
| **Requests to models**, only with CBSCode model access. They pass through our gateway, which doesn't store prompts or answers | **Model calls with your own key, subscription, or model server.** They go straight to that provider or model |

Before anything leaves, the agent masks the values in your vault and about seventy known token formats. It can't recognize a secret that isn't in the vault and has no known format. CBSCode is not end-to-end encrypted: lane chat is processed and stored on our servers so that the panel can show it.

## What you need

- A Linux computer, server, or virtual machine with systemd, on a 64-bit Intel, AMD, or ARM processor
- At least 4 GB of memory and 20 GB of free disk space
- Debian 12 or 13, Ubuntu 22.04, 24.04, or 26.04, or version 9 of RHEL, Rocky Linux, AlmaLinux, Oracle Linux, or CentOS Stream. Other systems may work, but we don't test them
- A CBSCode organization. If you don't have one, start at [cbscode.com](https://cbscode.com)

The installer brings what's missing: Docker, git, and nftables. The details, such as the Linux kernel that lanes need, are in [Requirements](https://cbscode.com/docs/requirements/).

## Install

1. In the panel, open **Settings › Machines** and go to **Add your own computer or server**. Choose **Linux**.
2. Open a terminal on the machine you want to add, as root or as a user who can use `sudo`. Copy the line from the panel, paste it, and press Enter.
3. The page continues automatically when your machine connects, and shows its checks. If one fails, it tells you what to fix.

The line downloads the newest install script and runs it:

```sh
curl -fsSL https://get.cbscode.com | sudo sh
```

In the panel, it also contains a one-time key for your organization, so copy it from there and don't share it. The script carries our release root key and checks the signature of everything it downloads before it unpacks or runs anything. If you'd like to compare the script with its published SHA-256 first, see [Verify the install script](https://cbscode.com/docs/install-checksum/).

To run the agent in containers, see [Docker mode](https://cbscode.com/docs/docker/).

## Updates and release notes

The agent updates itself, and it installs only releases signed with our keys. If an update fails its health check, the previous version comes back. You can choose the channel, stay on one version, or turn updates off: see [Updates](https://cbscode.com/docs/updates/).

What's new in each version is in the [release notes](https://cbscode.com/changelog/).

## Remove it

```sh
sudo cbscode-agent uninstall --dry-run   # shows what would happen
sudo cbscode-agent uninstall
```

[Uninstall](https://cbscode.com/docs/uninstall/) explains what's deleted and what stays.

## Get help and report a problem

1. Run `sudo cbscode-agent doctor`. It names the likely cause and changes nothing. [Troubleshooting](https://cbscode.com/docs/troubleshooting/) explains its messages.
2. If that doesn't help, [open an issue](https://github.com/cbs-code/cbscode-agent/issues/new/choose). For a question or an idea, start a [discussion](https://github.com/cbs-code/cbscode-agent/discussions).
3. For anything about your account, your organization, or a payment, write to **support@cbscode.com**.

Issues are public. Never post keys, tokens, passwords, one-time keys, or private host names. The agent masks its own output, but read it before you paste it.

## Report a security issue

Write to **security@cbscode.com**, never in a public issue. [SECURITY.md](SECURITY.md) says what to send.

## License

© 2027 CBSAlgo Inc. All rights reserved. Use is subject to CBSCode's [Terms of Service](https://cbscode.com/terms/). The agent includes third-party software under its own licenses: see [NOTICE](NOTICE).
