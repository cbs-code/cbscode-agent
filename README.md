<div align="center">

# CBSCode agent

**The part of CBSCode that runs on your own server.**

AI coding agents, called *lanes*, that build and run your software on your machine, next to your code and your secrets.
You give tasks, follow progress and approve the risky steps from one web panel.

[Website](https://cbscode.com) · [Documentation](https://cbscode.com/docs/) · [Release notes](https://cbscode.com/changelog/) · [Security & data](https://cbscode.com/security/) · [Try the demo](https://cbscode.com/demo/)

</div>

> [!IMPORTANT]
> **The source code is not in this repository yet.** This repository is where the agent's source will be published.
> It holds this README and the folder layout the code will arrive in. The code arrives with the first open-source
> release, in one commit; until then the agent is distributed only as signed releases from `get.cbscode.com` and
> `releases.cbscode.com`. CBSCode itself is in an **invite-only beta**.

> [!NOTE]
> The agent for **macOS** and for **Windows** is in development in its own repositories:
> [cbscode-agent-macos](https://github.com/cbs-code/cbscode-agent-macos) and
> [cbscode-agent-windows](https://github.com/cbs-code/cbscode-agent-windows). This repository is the Linux agent, the
> only supported platform today.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/today-get-started-dark.webp">
    <img alt="The Today page of the CBSCode panel for a new organization: a Get started card with two steps, Connect your machine and Choose your AI models, and empty Waiting for you, Stuck, Finished today and Running now cards." src="docs/images/today-get-started-light.webp" width="900">
  </picture>
  <br><sub>The panel's <b>Today</b> page for a new organization (demo data). Screenshots follow your GitHub theme.</sub>
</p>

---

## Contents

1. [What CBSCode is](#1-what-cbscode-is)
2. [Lanes, the Chief lane and workers](#2-lanes-the-chief-lane-and-workers)
3. [How the self-hosted agent works](#3-how-the-self-hosted-agent-works)
4. [What runs on your machine and what runs in CBSCode's cloud](#4-what-runs-on-your-machine-and-what-runs-in-cbscodes-cloud)
5. [What data leaves your machine, and what never does](#5-what-data-leaves-your-machine-and-what-never-does)
6. [Security model](#6-security-model)
7. [Requirements](#7-requirements)
8. [Install](#8-install)
9. [First run: connect the machine, choose models](#9-first-run-connect-the-machine-choose-models)
10. [Working with lanes](#10-working-with-lanes)
11. [Command line reference](#11-command-line-reference)
12. [Configuration files and policy](#12-configuration-files-and-policy)
13. [Updates and rollback](#13-updates-and-rollback)
14. [Uninstall](#14-uninstall)
15. [Logs and troubleshooting](#15-logs-and-troubleshooting)
16. [FAQ](#16-faq)
17. [Roadmap](#17-roadmap)
18. [Repository layout](#18-repository-layout)
19. [Contributing](#19-contributing)
20. [Reporting a security issue](#20-reporting-a-security-issue)
21. [License](#21-license)

---

## 1. What CBSCode is

CBSCode is a team of AI coding agents that work on your real repositories. Each agent is a **lane**: a long-running
agent with its own role, its own repositories, its own chat and its own model. You run one lane for the backend, one
for the mobile app, one for the infrastructure, and brief each of them in plain language, the way you would brief a
colleague.

The lanes do not run on CBSCode's servers. They run on **your** Linux server, inside a container started by the
**CBSCode agent**, the program this repository is for. The agent keeps an outbound, mutually authenticated connection
to CBSCode. CBSCode runs the web panel, the coordination, accounts and billing; the work itself (reading your code,
running commands and tests, pushing branches) happens on your machine.

What you get:

| | |
|---|---|
| **Lanes** | Long-running agents, each with a role, repositories, a chat, a model and a budget. |
| **Chief lane** | One per organization. It plans your projects with you, hands tasks to the other lanes and brings decisions to you. |
| **Task board** | Every request becomes a tracked task: who asked, what it is about, its state, what was delivered. |
| **Approvals** | Risky steps stop and wait for a person. Tiers decide what needs whom; the rules are enforced **on your machine**. |
| **Workers** | Lanes hand large jobs (a migration, a refactoring across many files) to workers that run in parallel on your machine. |
| **Change requests and a merge gate** | Lanes deliver through branches and change requests; a change is merged only when its checks are green. |
| **Vault** | Keys, tokens and passwords live on your machine. Lanes use them without seeing them; CBSCode cannot read them. |
| **Models of your choice** | Your own API key, your own Claude, ChatGPT or Google subscription, your own model server, or CBSCode model access paid per token. |
| **Git of your choice** | GitLab, GitHub, or **local Git** hosted by the agent itself, so you need no Git service at all. |
| **Web panel** | One panel in English and Turkish for chat, tasks, approvals, changes, code, vault, usage and billing. Phone apps for iOS and Android are coming. |

### A project with nothing else to set up

You do not need any other tool to start. A new organization can go from sign-up to a working project with only the
things CBSCode brings:

- **Code hosting**: the agent hosts Git repositories on your machine (*local Git*), and changes are reviewed and merged
  on the panel's *Changes* page. GitHub and GitLab are optional.
- **Models**: CBSCode model access needs no provider account; usage is paid per token from your organization's
  prepaid balance at published prices. Your own keys, subscriptions or a local model server are optional.
- **Planning**: tell the Chief lane what you want to build in a few sentences. It lists what is needed for the
  project, explains how to get each item, and proposes the lanes that will do the work. Nothing is made before you
  agree.

What CBSCode does not provide today: a place to **host** what your lanes build. CBSCode Hosting and a domain service
are being built and are not open to customers yet (see the [roadmap](#17-roadmap)); until then your lanes deploy to
infrastructure you already have.

---

## 2. Lanes, the Chief lane and workers

### Lanes

A lane has:

- a **role**, written by you, that says what it looks after and how;
- the **repositories** it may work on;
- a **chat** with you and your team, kept as its history;
- a **model**, from one of your model connections, and a **budget**;
- a **workspace** and a **memory** on your server, under the agent's state folder.

A lane runs on one of four engines, chosen by the model you give it:

| Engine | Used for |
|---|---|
| **Claude Code** | Anthropic models, with your API key or your own Claude subscription |
| **Codex CLI** | OpenAI models, with your API key or your own ChatGPT subscription |
| **Gemini CLI** | Google models, with your API key or your own Google subscription |
| **OpenCode** | every other model: OpenRouter keys, local model servers and CBSCode model access |

The providers' clients are their own, **unmodified** releases, pinned to a version and checked against a checksum at
every start; their own auto-updaters are off, and a new version arrives only with a signed CBSCode release. Every
engine's tool calls go through the same policy on your machine.

You make a lane under *Settings › Lanes* in one of two ways: describe what it should do (a model on **your own
machine** reads it and proposes a template, the facts it still needs and its questions), or pick a template from the
gallery. You can also **import an existing Claude Code, Codex or Antigravity session** as a new lane, with its whole
conversation as history (see [`import`](#11-command-line-reference)).

### The Chief lane

Every organization has exactly one Chief lane. It plans, hands tasks to the lanes and brings decisions to you. Its
highest tier is fixed at **T2**, so it can read and hand out work but cannot itself make changes with effects
outside its own space (see [tiers](#decided-on-your-machine-tiers-and-presets)). Its charter and rules come with CBSCode; you can rename it and
change its model and budget.

### Workers

A worker is a separate job that a lane hands a large piece of work to. The lane writes the brief, the worker does the
work alone, and the lane stays free to talk. On your machine:

- each job has its **own folder** with its own clone of the repository and its own branch, `cbscode/<job>`;
- its engine runs as a **transient systemd unit** of the agent's user (or as a sibling container in Docker mode),
  capped in memory, processes and CPU, with a deadline;
- it sees only its own job folder: the vault, the keys, the lanes' workspaces, other jobs, home folders and the Docker
  socket are hidden from it;
- on a systemd installation it runs under a **Landlock** rule set made before its engine starts. On Linux 6.7 or newer
  its TCP connections are limited to the agent's local port (where the model proxy answers); on older kernels its
  network is the machine's and the job's status says `network: open`. A kernel without Landlock does not start a
  worker at all;
- it holds **no Git credential** and cannot commit or push. When it ends, the agent commits what it left, pushes the
  job's branch and opens or updates **one change request** with the worker's report as its description. A real merge
  conflict is never forced.

CBSCode stores only the status and a summary of each job (at most 4 KB, masked on your machine). The job's full
session stays in the job folder on your machine.

---

## 3. How the self-hosted agent works

```mermaid
flowchart LR
    subgraph you["You and your team"]
        browser["Browser<br/>(passkey for signed approvals)"]
    end

    subgraph cloud["CBSCode (runs with us)"]
        panel["Web panel"]
        coord["Coordination<br/>tasks, approvals, lane chat"]
        acct["Accounts and billing"]
        gw["Model gateway<br/>(only with CBSCode model access)"]
    end

    subgraph machine["Your Linux server"]
        agent["cbscode-agent<br/>(service, user cbscode, no root)"]
        vault[("Vault<br/>sealed secrets")]
        policy["Policy check<br/>+ policy.local.yaml"]
        proxies["Model proxy and Git proxy<br/>(add keys on the way out)"]
        net["cbscode-agent-net<br/>(root unit: nftables firewall)"]
        subgraph engine["Engine container (signed image)"]
            lanes["Lanes<br/>Claude Code · Codex CLI · Gemini CLI · OpenCode"]
        end
        workers["Workers<br/>(own unit, own clone, Landlock)"]
    end

    git["Your Git<br/>GitLab · GitHub · local Git"]
    models["Your models<br/>provider API · subscription · local server"]

    browser -- "TLS" --> panel
    agent -- "outbound WebSocket, mutual TLS<br/>(no inbound port)" --> coord
    lanes -- "every tool call" --> policy
    lanes --> proxies
    proxies --> git
    proxies --> models
    proxies -. "optional" .-> gw
    agent --- vault
    agent --> workers
    net -. "decides where the engine's packets may go" .- engine
```

In words:

1. **You install one service** on your server: `cbscode-agent`, running as the system user `cbscode`, **without root
   rights**. One small root unit, `cbscode-agent-net`, applies the lanes' firewall; a root helper,
   `cbscode-agent-update`, puts verified updates in place.
2. **The agent connects out.** Enrollment and the link go to `agent.cbscode.com:443`: a WebSocket, with mutual TLS
   inside it, opened from your side. You open no inbound port; nothing on the internet connects to the agent. The link
   runs its own TLS from your machine to CBSCode's server, so the content delivery network in front of CBSCode carries
   it without reading it.
3. **Lanes run in the engine**, one container per organization that the agent starts from the **signed engine image**
   of the release. Images are loaded from the release with `docker load`, never pulled from a registry. The
   container runs with a read-only root file system, every capability dropped, `no-new-privileges`, and a user that
   is never root.
4. **Every tool call of a lane is decided on your machine** before it runs: classified into a tier, checked against
   your organization's preset and the machine's own ceiling (`/etc/cbscode/policy.local.yaml`), and either allowed,
   denied or held for an approval. CBSCode's servers carry your approval to the machine; the machine checks it.
5. **Secrets stay outside the container.** Lanes reach Git through the agent's Git proxy with short-lived tickets, and
   models through the agent's model proxy with a token worth nothing outside the machine. The proxies add your real
   token or key on the way out.
6. **Everything that leaves is masked first.** Lane chat, tool output, worker summaries, check results and the agent's
   own logs pass the agent's masker, which removes vault values and known secret shapes before anything is sent.
7. **When the link is down**, T0 to T2 calls keep working as your preset says; T3 and T4 calls wait and are offered
   again when the link is back. Events are kept in an offline queue (2 GiB, 7 days by default) until they can be
   delivered.

---

## 4. What runs on your machine and what runs in CBSCode's cloud

| On your machine (the agent) | In CBSCode's cloud (run by us, not open source) |
|---|---|
| Lanes and workers, in containers and units the agent starts | Web panel |
| The vault: API keys, tokens, passwords | Coordination: tasks, approvals, lane chat, change requests |
| Repositories and Git access (GitLab, GitHub or local Git) | Accounts, organizations, members and roles |
| Model connections with your own key, your own subscription or your own model server | Plans, balance and billing (card payments by Stripe) |
| The policy check and the machine's own policy file | The model gateway, used only with CBSCode model access |
| Worker sessions, step by step | Release store and install script hosting |
| The firewall of the lanes' network | |

The control plane and its database run on Hetzner servers in the EU. The panel is reached through Cloudflare, which
handles panel traffic unencrypted at its edge and is one of CBSCode's sub-processors; the agent's link is end-to-end
TLS from your machine to CBSCode's server inside that connection. The full list of sub-processors is at
[cbscode.com/subprocessors](https://cbscode.com/subprocessors/).

There is **no self-hosted control plane** on any plan, Enterprise included. Only the agent is self-hosted, and only
the agent's source is published here.

---

## 5. What data leaves your machine, and what never does

### Never leaves your machine

- **Vault values.** A secret you type into the panel is **sealed in your browser** to that machine's vault key
  (elliptic-curve key agreement on P-256 and AES-256-GCM, done in the browser) before it is sent. CBSCode's servers
  carry the sealed box and **cannot open it**; only the machine can. The panel shows the fingerprint of the machine's
  vault key next to the field, so you can compare it with what `cbscode-agent status` prints on the machine.
- **The sign-in of your own Claude, ChatGPT or Google subscription.** It runs in a one-off container on your machine,
  between you, the provider's client and the provider. Its files stay in a folder the agent creates and never opens.
- **Your repositories.** CBSCode holds no copy of them.
- **Worker sessions.** What a worker did, step by step, stays in its job folder. A live view of a running worker is
  relayed to your browser and not stored.
- **Model calls made with your own key, your own subscription or to your own model server.** They go from your server
  to the provider or the model, not through CBSCode.
- **The machine's own policy file**, `/etc/cbscode/policy.local.yaml`. CBSCode never reads it from outside.

### Leaves your machine (masked first)

- **Lane chat, in full**: your messages, the lane's answers, its tool calls and their output, including any code or
  command output that ends up in them. It is stored by CBSCode for your plan's retention period (14 days on Free,
  30 on Starter, 90 on Pro, one year on Team, as agreed on Enterprise).
- **The status and a short summary of each worker job** (at most 4 KB).
- **Check results** of local checks (a short summary, at most 4 KB).
- **Machine status**: system checks, versions, update state.
- **With CBSCode model access only**: the requests your lanes send to models pass through CBSCode's model gateway to
  OpenRouter and then to the model's provider. The gateway records token counts and cost; it does **not** store
  prompts or answers.

### Masking, and where it stops

Before anything leaves, the agent masks every vault value (also base64, hex, URL- or JSON-escaped, or cut in parts),
the agent's own keys and tokens, and about seventy known token shapes (cloud keys, Git tokens, private-key blocks,
`Authorization` headers and others). What masking **cannot** catch:

- a secret that is **not in the vault** and has no credential name in front of it (`DB_PASSWORD=…`, `--api-key …`)
  and no known shape;
- short or word-like vault values (shorter than 8 characters, or shaped like a word or a number), which are masked only
  where they stand as a whole word;
- parts of a structured vault value (JSON, YAML, `.env`, …) under a name that does not say they are secret and that
  read as ordinary text;
- a value printed reversed, spaced out, with its case changed or in another unusual encoding;
- **a message you type into a lane's chat**: it reaches CBSCode before the agent sees it;
- a single line longer than 256 KB is released at that size, and a secret that spans the cut may be missed.

Put the secrets your lanes may meet into the vault, so they are known.

> [!WARNING]
> **CBSCode is not end-to-end encrypted.** Connections use TLS, and mutual TLS between the agent and CBSCode. Lane chat
> content is processed and stored on CBSCode's servers so the panel can show it. Take this into account if your
> policies restrict where conversation content may be stored.

---

## 6. Security model

This section says what protects what, and where each protection ends. The same text, kept current, is at
[cbscode.com/security](https://cbscode.com/security/).

### Outbound only, mutually authenticated

- The agent opens the connection; you expose no service.
- Agent and CBSCode authenticate each other with certificates. A machine joins with a **one-time enrollment token**
  from the panel: valid once, for 15 minutes, typed on the machine (or read from `CBSCODE_ENROLL_TOKEN` for unattended
  installs) and **never part of a command line**, so it does not end up in shell histories or process lists.
- A cloned disk or image is detected: each copy needs its own enrollment.

### Decided on your machine: tiers and presets

Every tool call of a lane (a command, a file change, a push) is classified by the agent into one of five tiers, using
a fixed rule set that ships with the agent:

| Tier | Meaning | Examples |
|---|---|---|
| T0 | read | reading files, listing, searching |
| T1 | harmless | running tests, building |
| T2 | a change inside the lane's own space | editing files in its workspace, committing to its own branch |
| T3 | a change with an effect outside | a deploy, a change on another server |
| T4 | high risk | destructive or irreversible actions |

The organization picks a preset:

| Preset | T0–T1 | T2 | T3 | T4 |
|---|---|---|---|---|
| **Safe** | runs | waits for a click | waits for a signed approval | waits for a signed approval |
| **Balanced** (default) | runs | runs; waits when a rule says so or the lane's budget is spent | waits for an approval: a click, an authenticator code or a signature | waits for a signed approval |
| **Automatic** | runs | runs | waits for an approval | waits for an approval; signed unless the machine's own file allows otherwise |

*Automatic* is meant to let T3 calls run after a passing review by two models on your machine. **That review is not
part of the agent yet**, so in the current version T3 waits for an approval under Automatic too.

An approval lets exactly one step run once, within 15 minutes.

### Passkey-signed approvals

When a call waits, the panel shows a card: what the lane wants to do, why, and on which machine. Whoever decides
proves it with one of:

- **a click** in the panel (the control plane's word);
- **a code** from an authenticator app (TOTP), asked again at the moment of the decision (also the control plane's word);
- **a passkey**: a signature of your device over exactly this request;
- **the phone app's device key** (the phone apps are coming).

The last two are **signatures the machine checks itself** against the approver keys it has pinned. Nobody who
controls CBSCode's servers can make up a signed approval. The first approver key is pinned when the machine enrolls,
which is why the setup asks you to add a passkey before you install. Later keys need an endorsement by an Owner's or
Admin's key that is already pinned (an Owner's key only by another Owner's key), or the six-word code with
`cbscode-agent approvers add` on the machine itself. `cbscode-agent approvers revoke` stops trusting a key at once.

### The machine's own ceiling

`/etc/cbscode/policy.local.yaml` is what **the owner of the machine** allows. Only root writes it, CBSCode never reads
it from outside and cannot change it, and the organization's settings can only be stricter. A file that is unsafe
(wrong owner, writable by others, a link, a duplicated or unknown key) makes **every part that needs it refuse to
act**; an unusable file is never treated as "no limit". See [configuration](#12-configuration-files-and-policy).

### Isolation of lanes

- **All lanes of one organization share one engine container, one user and one network.** The boundary in this
  version is the organization, not the lane.
- **A lane can write only inside its own area**: its workspace, its memory and its own temporary folder. This needs a
  Linux kernel that supports it (Landlock) and holds for every lane, whatever engine runs it. A machine that cannot
  fence lanes says so plainly; `cbscode-agent fence-probe` is the check the installer runs.
- **A lane can read the files of the other lanes** on the same machine. Per-lane settings (roles, rules, who may see a
  lane) organize the work; they do not isolate one lane's reads from another's.
- **The command check is not a sandbox.** It recognises risky acts in the forms it knows, and a program can do more
  than its command line shows. The write limit above is what keeps a lane inside its area.

### Secrets used without being seen

Lanes never hold your Git token, your model key or a vault password:

- **Git**: clone, fetch and push go through the agent's Git proxy with a short-lived ticket for one repository. The
  proxy lets a lane push only its own branches (`lane/<lane>/<topic>`): never a tag, a deletion, `main`, another lane's
  branch or a worker's branch, and never a push with push options. Every push is recorded.
- **Models**: the lane's client talks to the agent's model proxy with a token worth nothing elsewhere; the proxy adds
  your key and counts every call against the lane's and the organization's budget.
- **SSH and HTTP**: a lane asks the vault to run one `ssh` or `curl` command with a secret. The agent checks the
  entry, the host, the program and the options against what the entry allows, runs the command and removes the secret
  from its output. The approval rules apply to that command like to any other.

This holds against the lanes, **not against the server you connect to**: that server sees the value, and a root
account there can capture an SSH password the next time it is used. Use accounts without root or sudo rights on the
machines your lanes reach; the vault page marks an SSH entry that signs in as `root`.

### The lanes' firewall

The engine runs on the agent's own bridge network (`cbscode-net`, `172.29.240.0/24` by default). An `nftables` table,
applied **by root, never by the agent**, decides what that bridge may reach:

| Destination | Default |
|---|---|
| This machine | only the agent's local API and model proxy ports, and DNS to the configured resolvers |
| Cloud metadata addresses (`169.254.0.0/16`, Azure's and Alibaba's), loopback, multicast, reserved ranges, other Docker networks | **never** |
| IPv6 from the bridge | dropped |
| Your private networks (10/8, 172.16/12, 192.168/16, 100.64/10) | **closed**; open all with `engine.network.private_egress: open`, or single addresses with `private_allow` |
| The internet | `engine.network.internet`: `all` (default), `allow-list` or `none` (nothing, not even DNS) |

The rule set is applied only when it is exactly what the release makes of your configuration; anything else closes
the bridge completely. A root timer compares the kernel's table with the applied one every 30 seconds and applies it
again if it changed, and the agent stops the engine when the firewall cannot be proved from inside the container.

What the firewall does not do: it does not separate lanes from each other, and with `internet: all` a lane can reach
any public address (and with `allow-list`, data can still leave through DNS queries to the configured resolvers;
only `none` closes DNS). On your own machine, what a lane can read it can send, with every key you give it: **give
lanes keys limited to what their project needs**, for example read-only or test keys.

### Docker access

The agent starts lanes through Docker, and access to Docker is equal to root on the machine. The installer adds the
user `cbscode` to the `docker` group and says so (`--no-docker-group` for experts who grant access another way). Use a
server meant for this work.

### The vault on disk

The vault is one encrypted file in `/var/lib/cbscode/vault/`, readable only by the agent's user. Each value is
encrypted with AES-256-GCM and the whole file carries a checksum. **Its key is in the same folder**: the encryption
protects a copy of the file alone (a backup without the key), not against someone with root or the agent's user on
that machine. A value never leaves the vault in clear: not in an answer to CBSCode, a log line or an error.

### If CBSCode's servers were taken over

An attacker could chat with your lanes and run what your preset lets run **without** an approval. They could **not**
pass an approval that needs a signature, read your vault, or install code on your machine. Choose the preset with
that in mind.

### Signed releases, and how to verify them

The agent installs only releases signed by CBSCode's keys, and never changes its own code in any other way:

- A **root key** (ECDSA P-256) signs the list of valid release keys, `keys.json`. Its private half is kept offline and
  never enters a build system. The install script and the agent carry its public half.
- **Release keys** sign each release's manifest: version, channel, and the SHA-256 and size of every file. Each
  release key is allowed only for the channels it lists. A key set is signed for at most **90 days** and carries a
  sequence number, so a withdrawn key stays withdrawn and an older key set is refused.
- The installer and the updater check the whole chain before they unpack or run anything, and keep each downloaded
  file only when its SHA-256 and size match the signed manifest. A release that is unsigned, signed by a withdrawn key,
  older than the running one, expired, or not for this machine's channel is never installed.

**What you can verify yourself today:**

1. **The install script.** The checksum form of the install command (see [Install](#8-install)) checks the install
   script's SHA-256 before it runs it. CBSCode publishes the checksum of every release's install script in two places
   besides the release files: the [release notes](https://cbscode.com/changelog/) and the end of the
   [Verify the install script](https://cbscode.com/docs/install-checksum/) page. Compare the value from a second
   source.
2. **The release.** The install script you ran verifies the signatures of `keys.json` and the manifest against the
   embedded root key, and every file against the signed manifest, before it changes anything. `--dry-run` downloads
   and verifies a release and prints what would be done without changing anything and without root.

The checksum catches an install script that is not the file the release published (a download changed on the way, a
changed file at the CDN or at the release store). It does not, and cannot, protect against a compromise of the
release build itself: that is what the signed release guards.

**What you cannot verify yet:** that a released binary was built from a given source, because the source is not
published yet. When it is, this repository will carry the source of each release with a manifest of every file, and
the release library (manifest, signing and verification) will be readable and runnable by hand. Reproducible builds
are planned work and will be described here once they can be demonstrated.

### What CBSCode does not claim

CBSCode holds no security certifications or third-party audit reports today.

---

## 7. Requirements

### The machine

The agent checks this itself when it enrolls and shows the result in the setup. A failed **required** check stops the
setup and says what to do; an **advice** check only warns.

| What | Needed | Check |
|---|---|---|
| Processor | x86_64 (64-bit Intel or AMD); aarch64 installs the agent only (no engine for ARM yet, so no lanes) | installer |
| Cores | at least 2 | advice |
| Memory | at least 4 GB | required |
| Free disk | at least 20 GB on the disk that holds `/var/lib/cbscode` | required |
| Docker | Docker Engine 24 or newer, rootful (the machine's own daemon), with the Compose plugin | required |
| Git | the `git` command (local Git needs Git 2.38 or newer) | required |
| Control groups | cgroup v2 | required |
| Clock | within 60 seconds of CBSCode's clock, kept by NTP | required |
| Operating system | one of the tested systems below | advice |
| Firewall | `nftables` | installer |
| Init | systemd (or the [Docker mode](https://cbscode.com/docs/docker/)) | installer |

### Tested operating systems

- Debian 12 and 13
- Ubuntu 22.04, 24.04 and 26.04
- Version 9 of Red Hat Enterprise Linux, Rocky Linux, AlmaLinux, Oracle Linux and CentOS Stream

Other Linux systems may work but are not tested, and the setup says so.

### Supported platforms

| Platform | State |
|---|---|
| Linux with systemd, x86_64 | **supported**: agent and lanes |
| Linux with systemd, aarch64 | the agent installs and connects; no engine for this processor yet, so no lanes |
| Docker (the agent in containers), x86_64 | **supported** |
| Rootless Docker | not supported: the installer and the system check refuse it |
| macOS | in development: [cbscode-agent-macos](https://github.com/cbs-code/cbscode-agent-macos) |
| Windows | in development: [cbscode-agent-windows](https://github.com/cbs-code/cbscode-agent-windows) |

### Network

Outbound only. You open no inbound port.

| Host | Port | What for | Needed |
|---|---|---|---|
| `agent.cbscode.com` | 443 | enrollment and the link | always |
| `releases.cbscode.com` | 443 | signed updates | for updates |
| `get.cbscode.com` | 443 | the install script; fallback for release files | to install |
| `models.cbscode.com` | 443 | CBSCode model access | only with it |

Your lanes also need whatever your work needs: your Git server, your model provider or model server, package
registries. An HTTP proxy is supported through `HTTPS_PROXY` / `NO_PROXY` in the service's environment (the link goes
through it as a `CONNECT` tunnel; SOCKS is not supported for the link). A proxy or firewall that inspects HTTPS breaks
the link's checks: exclude the CBSCode hosts from inspection.

### Your browser

Any current browser. Passkeys for signed approvals need a browser and device that support them.

---

## 8. Install

The panel's **Connect your machine** step shows the install command with the current release's address and checksum
already filled in, and a **one-time enrollment token** next to it. Copy the command from the panel. The token is
never part of the command; the installer asks for it.

### The checksum-verified command (recommended)

```sh
d=$(mktemp -d) &&
  curl -fsSLo "$d/cbscode-install.sh" https://get.cbscode.com/beta/<VERSION>/install.sh &&
  { echo "<SHA256>  $d/cbscode-install.sh" | sha256sum -c --status - ||
    { echo "cbscode-install.sh: SHA-256 check failed; nothing was run" >&2; false; }; } &&
  sudo sh "$d/cbscode-install.sh" --install-prereqs --docker-group --channel beta
```

It downloads the install script of one exact release into a new folder only you can write to, checks its SHA-256 and
runs it only when it matches. At the time of writing the newest release is **0.1.0-beta.17**, whose install script is
`https://get.cbscode.com/beta/0.1.0-beta.17/install.sh` with SHA-256
`ef7484d19bcda892d0ddcd29c1187e738fd6cdd6cbc92edbb6ef407e6cb08487`. Always take the current values from the panel,
the [release notes](https://cbscode.com/changelog/) or the [checksum page](https://cbscode.com/docs/install-checksum/).

### The one-line command

```sh
curl -fsSL https://get.cbscode.com | sudo sh -s -- --install-prereqs --docker-group --channel beta
```

This runs whatever install script the server sends at that moment, without checking its checksum first. Both forms
install the same agent the same way, and both verify the signed release before anything is unpacked.

Keep `--channel beta` while CBSCode is in beta: there is no stable release yet. `--install-prereqs` and
`--docker-group` are what the installer does by default after 0.1.0-beta.17; the panel still adds them for older
installers.

### What the installer does

1. When Docker (with its Compose plugin), git or nftables is missing, it says what is missing and why, then installs it
   with your distribution's package manager (apt, dnf or pacman). On Debian 12 and the RHEL family it adds Docker's
   official repository after checking its signing key against the fingerprint Docker publishes. A machine that
   already has them is left as it is.
2. Downloads the release description and **checks its signatures against the key built into the script**, before it
   unpacks or runs anything.
3. Unpacks the agent under `/opt/cbscode`, creates the system user `cbscode` and installs the service `cbscode-agent`.
4. Loads the engine image from the release, never from a registry.
5. Asks for the enrollment token on the terminal, without showing what you type, and enrolls the machine. It finds the
   release first, so nobody types a token into a run that cannot install anything. Without a terminal (a script,
   cloud-init) it installs the agent but does not enroll, and prints the command that enrolls it.

### Install script options

Options go at the end of the command (after `sudo sh "$d/cbscode-install.sh"`, or after `sudo sh -s --`).

| Option | What it does |
|---|---|
| `--channel NAME` | release channel: `stable`, `beta` or `internal`; written to `agent.yaml` as `update.channel` |
| `--pin VERSION` | take this version and no other (`update.pin`) |
| `--base-url URL` | the release store (default `https://releases.cbscode.com`) |
| `--fallback-url URL` | where the same files are read when the store does not answer (default `https://get.cbscode.com`) |
| `--prefix DIR` | install folder (default `/opt/cbscode`) |
| `--no-start` | install and enroll, but do not start the service |
| `--no-docker-group` | do not add `cbscode` to the `docker` group (without Docker access the agent starts no lanes) |
| `--install-prereqs`, `--docker-group` | install missing prerequisites; let the agent use Docker (default after 0.1.0-beta.17) |
| `--dry-run` | download and verify the release, print what would be done; changes nothing, needs no root |
| `--uninstall` | stop the service and remove the agent; configuration and data are kept |
| `--lang en` / `--lang tr` | language of the messages |

### Docker mode

The agent can also run as containers (x86_64): the agent itself and a small root loop that keeps the lanes' firewall
in place, from the release's `compose.yaml`; the engine is a third container the agent starts. All images are loaded
from the release files. The agent container gets the Docker socket (equal to root on the machine) and runs read-only,
without capabilities and without new privileges. The steps, with every file's SHA-256, are on the panel's **Docker**
tab and at [cbscode.com/docs/docker](https://cbscode.com/docs/docker/).

### Installing prerequisites by hand

If you prefer to install Docker, git and nftables yourself first, the commands for each distribution (with the
signing-key fingerprints to check) are in the [quickstart](https://cbscode.com/docs/quickstart/). For example, Ubuntu
22.04 and 24.04:

```sh
sudo apt-get update && sudo apt-get install -y docker.io docker-compose-v2 nftables git
```

---

## 9. First run: connect the machine, choose models

Setup is **two steps**. Each one is tested from your own machine before *Next* opens, so a wrong key or a blocked
network shows up here and not in the middle of a task. You can leave at any time and come back where you left.

### 1. Connect your machine

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/setup-connect-machine-dark.webp">
    <img alt="Setup, step 1 of 2: Connect your machine. First add a passkey as approver key, then add a machine with the install command and a one-time enrollment token." src="docs/images/setup-connect-machine-light.webp" width="900">
  </picture>
</p>

1. **Add a passkey first.** The machine accepts approvals only from keys it trusts, and it trusts the first one from
   its first minute. You can do it later, but the machine then refuses signed approvals until you add a key and pin it
   there.
2. **Create a token and run the install command** on the server, as a user who may use `sudo`. Paste the token when
   the installer asks; what you paste is not shown.
3. The panel shows the machine's **system checks** as they come in: operating system, memory, disk, Docker, the
   connections to CBSCode and the clock. A failed check says on its own line what to fix; fix it and press **Check
   again**.

Your code is then kept on the machine with **local Git**, with nothing to set up. To use GitHub (github.com or GitHub
Enterprise Server 3.9+, with a fine-grained token, a classic token or a GitHub App the setup creates for you) or GitLab
(gitlab.com or your own server, with an access token) instead, choose *Use GitHub or GitLab instead* on this step or
connect them later in *Settings*. Tokens and App keys go into the machine's vault.

### 2. Choose your AI models

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/setup-choose-models-dark.webp">
    <img alt="Setup, step 2 of 2: Choose your AI models, with three choices: Use my subscription, CBSCode model access, My own API keys, and an Advanced section for your own model server." src="docs/images/setup-choose-models-light.webp" width="900">
  </picture>
</p>

Pick one or more:

| Choice | How it works |
|---|---|
| **Use my subscription** (Claude, ChatGPT or Gemini) | You sign in **on the server, in a terminal**, with the provider's own sign-in: `cbscode-agent login claude` (or `codex`, `gemini`). CBSCode never sees the sign-in. You use your plan under the provider's terms; dollar budgets do not apply, and the panel shows the usage the client reports. |
| **CBSCode model access** | No provider account. Paid per token from your organization's prepaid balance at the prices published on the Wallet's *Model prices* page. A new organization starts at $0, so top up first. |
| **My own API keys** (Anthropic, OpenAI, Google or OpenRouter) | The key is sealed in your browser to the machine's vault. Calls go from your server to the provider, which bills you directly. The key never enters the engine container. |
| **Advanced: your own model server** | vLLM, llama.cpp, Ollama, LM Studio or any OpenAI-compatible server. The setup tests that it answers, its model list and its context window. `https` to any host, plain `http` only to the machine itself or a private address. |

Under *Advanced* you also set the model of each role. The step is done when your machine reached the model you chose
and got an answer.

> [!NOTE]
> **Subscriptions and provider terms.** Anthropic's terms for Claude Code allow an end user to sign in to the
> unmodified Claude Code with their own Claude subscription, also where a platform runs it for them. Google's terms
> for Gemini CLI do not let third-party software use the services behind Gemini CLI's own sign-in; CBSCode only starts
> Google's own, unmodified Gemini CLI on your machine and never uses the sign-in itself, but Google has not expressly
> approved this use. If a provider objects, subscription sign-in may be switched off for that provider; an API key
> keeps working. The sign-in folder is inside the engine container: the policy refuses lanes' tools access to it, but
> in this version that is a rule of the policy, not a wall.

### Then: tell the Chief lane what to build

When both steps are done, say in a few words what you want to build. The Chief lane starts on your machine, lists
what the project needs, and proposes the lanes that will do the work.

---

## 10. Working with lanes

### Give a task

Open the lane and write the task in plain language. The lane works in its own workspace on your server: it reads the
code, runs commands and tests, and asks before every step your approval rules send to a person. Every request becomes
a task on the board; when a lane needs you (an approval, a question, a decision), it says so on the task and in your
notifications.

### Rules

Rules are standing instructions in Markdown: organization rules for every lane, and lane rules on top. They guide the
models; they **enforce nothing** (what a lane is allowed to do is decided by the approval rules on your machine). Every
save is a new, immutable version; a save that looks like it holds a secret is refused. Limits: 12 KB for the
organization, 4 KB per lane, 16 KB together, 64 sections.

### Delivering a change

A lane works on its own branches, `lane/<lane>/<topic>`, and proposes its work as **one change request per branch**: a
merge request on GitLab, a pull request on GitHub, a change on the *Changes* page for local Git. A change is merged
only when its **checks are green at its current head**: either the lane asks the **merge gate** (which merges only on
a green pipeline at exactly the head it was given), or an Owner or Admin merges it on the *Changes* page. Neither the
change-request tools nor workers merge anything on their own.

A repository without CI can use **local checks**: the agent runs the repository's test command on your machine, in a
unit without network (or a separate container in Docker mode), and counts the result as the change's checks.

### Browsing code

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/code-dark.webp">
    <img alt="The Code page: a repository's file tree, a TypeScript file with syntax highlighting, and a Blame panel showing which commit and which author or lane changed each range of lines." src="docs/images/code-light.webp" width="900">
  </picture>
  <br><sub>The panel's <b>Code</b> page: files, history and who changed each line, a person or a lane (demo data).</sub>
</p>

### Keeping secrets in the vault

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/vault-dark.webp">
    <img alt="The Vault page: each machine with its vault key fingerprint and its entries, for example a token limited to one host and one lane." src="docs/images/vault-light.webp" width="900">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/vault-add-secret-dark.webp">
    <img alt="Adding a secret on a machine: name, kind, how the value goes in (for example as an Authorization request header with a Bearer prefix) and the hosts it may be sent to." src="docs/images/vault-add-secret-light.webp" width="900">
  </picture>
  <br><sub>Each machine keeps its own vault. An entry says how its value is used and which hosts and lanes may use it.</sub>
</p>

Owners and Admins add and remove entries from the panel. The machine decides whether CBSCode may change its vault at
all (`vault.remote_write: allow | confirm | deny` in `policy.local.yaml`).

---

## 11. Command line reference

The installer puts the agent under `/opt/cbscode/agent/current/` and does not add it to your `PATH`. Below,
`cbscode-agent` stands for that program, run as the right user:

```sh
# as the agent's service user (most commands)
sudo runuser -u cbscode -- /opt/cbscode/agent/current/bin/cbscode-agent doctor

# as root (uninstall, approvers revoke, update root, firewall, engine remove)
sudo /opt/cbscode/agent/current/bin/cbscode-agent uninstall --dry-run

# in Docker mode, from the folder that holds compose.yaml
docker compose -p cbscode --env-file /etc/cbscode/docker.env -f compose.yaml run --rm --no-deps agent doctor
```

`cbscode-agent import` is the exception: run it as the user who owns the sessions you import. Messages are in English,
or in Turkish with `--lang tr` or a Turkish locale.

### Options of every command

| Option | What it does |
|---|---|
| `--config FILE` | configuration file (default `/etc/cbscode/agent.yaml`; also `CBSCODE_AGENT_CONFIG`) |
| `--state-dir DIR` | state folder (default: the configuration's, else `/var/lib/cbscode`; also `CBSCODE_STATE_DIR`) |
| `--lang en\|tr` | language of the messages (default: the terminal's locale) |
| `--version` | print the version and exit |

### Commands

This list is the command set of release 0.1.0-beta.17.

| Command | What it does |
|---|---|
| `run [--allow-root]` | run the agent in the foreground (what the service does); it refuses to run as root unless told |
| `status` | show whether the agent is running on this machine (also prints the vault key fingerprint the panel shows) |
| `doctor [--json]` | find out what keeps this machine from working with CBSCode: the agent, the way to each CBSCode host step by step, the clock and the system checks. Reads and connects only; exit code 0 = nothing needed is wrong |
| `enroll [--token-stdin] [--platform systemd\|docker]` | enroll this machine with a one-time enrollment token (asked on the terminal unless `--token-stdin`) |
| `approvers list` | list the approver keys this machine trusts |
| `approvers add WORD…` | pin an offered key by the six-word code CBSCode shows for it |
| `approvers revoke FINGERPRINT` | stop trusting a key now (the fingerprint, or its first 12 or more hex digits) |
| `standing list` / `standing revoke ID` | show the standing approvals this machine holds (an approval an Owner signs in advance for a bounded kind of work), or stop using one here for good |
| `policy show [--json]` | print the policy this machine applies and where each rule came from |
| `login claude\|codex\|gemini [--status]` | sign in to a provider's own client with your own subscription, in this terminal; `--status` only shows the client's own status |
| `logout claude\|codex\|gemini` | sign the organization out of a provider's client |
| `import list [CLIENT]` | list the Claude Code, Codex or Antigravity sessions of your user that can be imported |
| `import CLIENT SESSION [--repo R] [--name N] [--ticket-stdin] [--home DIR] [--port P]` | bring one session in as a new lane, with the one-time import ticket from the panel (never a command-line argument) |
| `logs [-n LINES]` | show the end of the agent's own log, masked (default 200 lines, at most 5000) |
| `update status` | what is installed and running, the channel and pin, the last check, the root helper's last answer |
| `update now` | ask the running agent to check for an update now (every rule of a signed update still holds) |
| `update root [--prefix DIR]` | what the root unit `cbscode-agent-update` runs when the agent asks |
| `images load ARCHIVE --keys … --keys-sig … --manifest … --manifest-sig … --channel …` | load a release's engine image, checked against its signed manifest (what the installer runs) |
| `firewall apply` / `firewall check` | apply the engine network's firewall, or compare the kernel's table with what was applied and re-apply (what the root units run) |
| `fence-probe` | ask whether this machine's kernel can keep lanes apart (one JSON line, for the installer) |
| `engine stop` / `engine remove` | stop this agent's engine; or, as root, remove its containers, networks and the bridge's firewall (what an uninstall runs) |
| `mcp …` | MCP servers you add on this computer for your lanes. **Present but switched off in the current release**: it answers "not available in this release" (see the [roadmap](#17-roadmap)) |
| `uninstall [--dry-run] [--yes]` | take this machine out of CBSCode: deregister it, shred its keys and vault, remove the units; workspaces are kept (as root) |

The reference generated from the agent's own help, for the current release, is at
[cbscode.com/docs/cli](https://cbscode.com/docs/cli/).

---

## 12. Configuration files and policy

| Path | What | Who writes it |
|---|---|---|
| `/etc/cbscode/agent.yaml` | the agent's settings; every key has a default, so it may be missing | root (the installer writes only the channel and pin) |
| `/etc/cbscode/policy.local.yaml` | the machine's own ceiling for what lanes may do | root only |
| `/etc/cbscode/docker.env` | user and group ids for Docker mode | root |
| `/var/lib/cbscode/` | the state folder: identity and keys, vault, offline queue, lanes' workspaces and memory, worker job folders | the agent (`cbscode`, mode 0700) |
| `/opt/cbscode/agent/current/` | the installed release | the installer and the update helper |

### `agent.yaml`

Read strictly: an unknown or duplicated key is refused with its dotted name; a file anyone may write, or owned by
another user than root or the agent's, is refused; an error names the file, the setting and the line, never the
value. It holds no secrets. Restart the agent after a change (`sudo systemctl restart cbscode-agent`).

```yaml
log:
  level: info
update:
  channel: beta
engine:
  memory: 12g
  network:
    private_egress: closed
    internet: allow-list
    internet_allow: ["203.0.113.0/24", "198.51.100.7:443"]
workers:
  mode: auto
```

The keys you are most likely to change:

| Key | Default | What it does |
|---|---|---|
| `log.level`, `log.format`, `log.file` | `info`, `json`, none | logging |
| `engine.memory`, `engine.cpus`, `engine.cpuset`, `engine.pids_limit` | `8g`, all but one CPU, every CPU, `4096` | the engine container's limits |
| `engine.clients` | all three | which providers' clients to run: `claude-code`, `codex`, `gemini-cli` |
| `engine.network.private_egress`, `private_allow` | `closed`, none | access to your private networks |
| `engine.network.internet`, `internet_allow` | `all`, none | access to the internet |
| `engine.network.subnet` | `172.29.240.0/24` | the lanes' network; must not overlap another network of the machine |
| `engine.network.dns` | the machine's resolvers | the DNS servers lanes may ask |
| `spool.max_bytes`, `spool.max_age_s` | 2 GiB, 7 days | the offline queue |
| `approvals.passkey_origins` | `https://app.cbscode.com` | the web origins whose passkey approvals this machine accepts |
| `workers.mode` | `auto` | `systemd`, `docker`, `auto` or `off` |
| `update.enabled`, `update.channel`, `update.pin`, `update.check_every_s` | `true`, `stable`, none, `21600` | updates |

Every key, with its default, is listed at [cbscode.com/docs/agent-yaml](https://cbscode.com/docs/agent-yaml/).

### `policy.local.yaml`

What the owner of the machine allows. Every key is optional and a missing file sets no limit; the organization's
settings are applied up to this ceiling and what is not applied is reported. The file is read again at every use.

```yaml
max_preset: balanced
require_signed: [T3, T4]
accept_proofs:
  T3: [webauthn, device, totp]
deny_tools: [webfetch]
deny_paths: ["/srv/backups/**"]
allowed_hosts: ["*.example.com"]
vault:
  remote_write: confirm
remote_policy_edit: allow
quiet_hours: {start: "22:00", end: "07:00", timezone: Europe/Istanbul}
git:
  import_paths: ["/srv/git/**"]
  import_networks: ["10.0.0.0/8"]
```

| Key | Values | What it does |
|---|---|---|
| `max_preset` | `safe`, `balanced`, `automatic` | the most open preset the organization may pick |
| `require_signed` | tiers, default `[T4]` | tiers whose approvals need a signature this machine checks |
| `accept_proofs` | per tier: `session`, `totp`, `webauthn`, `device` | the only proofs an approval may carry at that tier |
| `deny_tools` | names (`*`, `?` allowed) | tools no lane may call |
| `deny_paths` | path patterns | paths no lane may read, write or delete |
| `allowed_hosts` | host patterns | the only hosts lanes may run remote commands on |
| `vault.remote_write` | `allow`, `confirm`, `deny` | whether CBSCode may change this machine's vault |
| `remote_policy_edit` | `allow`, `deny` | whether the organization's policy may change anything here |
| `quiet_hours` | `{start, end, timezone}` or `off` | T3/T4 approval requests raised in this span are delivered when it ends |
| `accepted_scripts` | `{path, sha256, tier, why}` | scripts someone read and accepted on this machine, with the tier they run at |
| `git.import_paths`, `git.import_networks` | patterns, networks | where local Git may import repositories from |

The file is trusted only when the folder and the file belong to root and cannot be written by others, it is a
regular file (not a link) of at most 256 KiB of UTF-8 YAML, and every key and value is valid. **Anything else makes it
unusable, and every part that needs it refuses to act.**

---

## 13. Updates and rollback

The agent checks for updates when its link comes up, every six hours while connected, and when you run
`cbscode-agent update now`.

1. **Verify and download**: the signed key set and manifest (see [signed releases](#signed-releases-and-how-to-verify-them)),
   every file against its SHA-256; then load and pin the new engine image.
2. **Verify again as root**: a separate root helper (`cbscode-agent-update.service`) checks the whole chain and every
   file again on its own copies before it puts anything in place.
3. **Wait for a quiet moment**: no lane in a turn and no tool call for two minutes, for at most 30 minutes; otherwise
   the update is postponed and tried again later.
4. **Switch and check health**: the link, the engine and a policy self-test.
5. **Roll back automatically**: if anything fails, the previous version is put back and the failure is reported.

In Docker mode a one-shot helper container from the new agent image recreates the agent container, keeps the previous
one until the update is confirmed, and puts it back if the new one fails.

| Setting | Where | What it does |
|---|---|---|
| channel | `update.channel`, the installer's `--channel` | the least stable channel this machine takes: `stable`, `beta` or `internal` |
| pin | `update.pin`, the installer's `--pin` | this version and no other |
| organization's channel | the Owner, on the *Organization* page | may choose this channel or a more stable one, never a less stable one |
| off | `update.enabled: false` | nothing is checked or installed |

A **security release** overrides a pin once its deadline has passed (the date its manifest names, or seven days after
its release). New releases reach machines in stages, and a rollout can be stopped. When a release needs a step from
you, its [release notes](https://cbscode.com/changelog/) say so and the
[updates page](https://cbscode.com/docs/updates/) keeps the list.

---

## 14. Uninstall

```sh
# 1. take the machine out of CBSCode (as root)
sudo /opt/cbscode/agent/current/bin/cbscode-agent uninstall --dry-run   # what would happen
sudo /opt/cbscode/agent/current/bin/cbscode-agent uninstall             # asks for "yes", then does it
```

In this order, saying each step as it goes: **stops** every unit of the agent (which also stops the engine);
**deregisters** the machine (CBSCode revokes its certificates; if CBSCode cannot be reached, remove the machine on the
*Machines* page); **shreds** the machine's private keys, the vault and the local secrets (overwritten, synced, deleted;
on an SSD, a copy-on-write file system or with snapshots and backups, older copies of those blocks may survive, and the
output says so); **removes** the unit files and worker settings.

**Kept**, and listed by path at the end: the lanes' workspaces and worker clones, the rest of the state folder, the
configuration in `/etc/cbscode`, the program files, the user `cbscode` and the engine images. Copy what you need first.

```sh
# 2. remove the program: the same install command, ending in --uninstall
sudo sh "$d/cbscode-install.sh" --uninstall

# 3. remove what is left, when you are sure
sudo rm -rf /var/lib/cbscode /etc/cbscode
sudo userdel cbscode
sudo docker image ls 'cbscode/*'   # then: sudo docker image rm the ones listed
```

Uninstalling does not delete what CBSCode stores for your organization (lane chat, task history, account); that
follows your plan and your organization's deletion.

---

## 15. Logs and troubleshooting

Start with the doctor. It only reads and connects:

```sh
sudo runuser -u cbscode -- /opt/cbscode/agent/current/bin/cbscode-agent doctor
```

It shows the agent (running, enrolled, what its link said last), the way to each CBSCode host step by step (proxy,
DNS, TCP, the proxy's `CONNECT`, TLS, one request; the first failing step ends the line with the address it tried and
the likely cause), the clock and the system checks. Run it with the same `HTTPS_PROXY` as the service.

Then the agent's own log, masked, and the units:

```sh
sudo runuser -u cbscode -- /opt/cbscode/agent/current/bin/cbscode-agent logs -n 200
systemctl status cbscode-agent cbscode-agent-net
```

| You see | What to do |
|---|---|
| no answer on port 443, not even a refusal | allow outbound TCP 443 to the CBSCode hosts (machine firewall, network firewall, cloud security group) |
| the certificate is not trusted, or is for another name | an inspecting firewall or proxy, or a captive portal: exclude the CBSCode hosts from HTTPS inspection |
| the certificate is not yet valid or expired | the clock is wrong: `sudo timedatectl set-ntp true` |
| the proxy wants a password (407) | put user and password in the service's `HTTPS_PROXY` |
| the enrollment token is not valid | a token works once, for 15 minutes: make a new one |
| the plan does not allow another machine | remove a machine or change the plan; the token was not used up |
| another connection took its place | the machine was cloned: each copy needs its own enrollment |
| this version of the agent is too old | `cbscode-agent update now`, or run the installer again |
| lanes do not start: Docker | `sudo usermod -aG docker cbscode && sudo systemctl restart cbscode-agent` (this access equals root) |
| lanes do not start: firewall | `systemctl status cbscode-agent-net`; check that `nftables` is installed |
| lanes do not start: aarch64 | there is no engine for ARM yet; use an x86_64 machine |
| the subscription client is not signed in | `cbscode-agent login claude --status` (or `codex`, `gemini`), then sign in again |

Still stuck? Write to **support@cbscode.com** with the output of `cbscode-agent doctor --json` and the end of the log.
Both are masked, but read them before you send them. The full table is at
[cbscode.com/docs/troubleshooting](https://cbscode.com/docs/troubleshooting/).

---

## 16. FAQ

<details>
<summary><b>Is CBSCode open source?</b></summary>

The **agent** (what you install on your machine) will be published here under the Apache License 2.0, starting with
the first open-source release. The control plane (web panel, coordination, billing, model gateway) is a hosted service
and is not published.
</details>

<details>
<summary><b>Where is the code?</b></summary>

Not here yet. This repository holds the README and the folder layout; the source arrives with the first open-source
release. Until then the agent is distributed only as signed releases.
</details>

<details>
<summary><b>Can CBSCode read my secrets?</b></summary>

No. A secret you type into the panel is sealed in your browser to the machine's vault key; CBSCode carries the sealed
box and cannot open it. Lanes use secrets through the agent without seeing them. What CBSCode does see is lane chat,
so do not paste secrets into messages, and read the masking limits in [section 5](#masking-and-where-it-stops).
</details>

<details>
<summary><b>Can CBSCode run commands on my machine?</b></summary>

CBSCode carries your team's messages and approvals; the lanes on your machine act on them, under the policy your
machine enforces. If CBSCode's servers were taken over, an attacker could chat with your lanes and run what your preset
lets run without an approval, but could not pass a signed approval, read your vault or install code on your machine.
Choose your preset, and the machine's own `policy.local.yaml`, with that in mind.
</details>

<details>
<summary><b>Do I need to open a port?</b></summary>

No. The agent only connects out, to port 443 of the CBSCode hosts.
</details>

<details>
<summary><b>Does the agent run as root?</b></summary>

No. The agent runs as the system user `cbscode`. The root parts are the firewall unit, the update helper and the
installer. The agent does use Docker, and Docker access is equal to root on the machine.
</details>

<details>
<summary><b>Are lanes isolated from each other?</b></summary>

Partly. Each lane can write only inside its own area (on kernels that support it), but all lanes of an organization
share one container, one user and one network, and a lane can read the files of the other lanes on the same machine.
</details>

<details>
<summary><b>Do I need GitHub, GitLab or a model provider account?</b></summary>

No. The agent can host Git repositories itself (local Git), and CBSCode model access needs no provider account. Both
are optional.
</details>

<details>
<summary><b>Can my model calls stay on my network?</b></summary>

Yes, with a model server on your network (vLLM, llama.cpp, Ollama, LM Studio or any OpenAI-compatible server). Lane
chat is still stored by CBSCode.
</details>

<details>
<summary><b>What does it cost?</b></summary>

The Free plan needs no card: one user, one machine, the Chief lane and 3 lanes, as many workers at a time as lanes,
lane chat kept for 14 days. Paid plans (Starter, Pro, Team; Enterprise by quote) and add-ons are on the
[pricing page](https://cbscode.com/pricing/). Model usage is not part of the plan price.
</details>

<details>
<summary><b>Does it work on macOS or Windows?</b></summary>

Not yet. Agents for both are in development in
[cbscode-agent-macos](https://github.com/cbs-code/cbscode-agent-macos) and
[cbscode-agent-windows](https://github.com/cbs-code/cbscode-agent-windows).
</details>

<details>
<summary><b>How do I get access to the beta?</b></summary>

Sign-up is open to invited people while CBSCode is in beta. Write to support@cbscode.com if you would like an
invitation.
</details>

---

## 17. Roadmap

> [!CAUTION]
> **Planned, not available.** Everything in this section is being built or planned. None of it can be used today, and
> none of it has a promised date.

| Item | State |
|---|---|
| **Open-source release of the agent** in this repository | planned; the code arrives in one commit with the first open-source release |
| **Reproducible release builds** and a documented independent rebuild | planned |
| **Agent for macOS** | in development: [cbscode-agent-macos](https://github.com/cbs-code/cbscode-agent-macos) |
| **Agent for Windows** | in development: [cbscode-agent-windows](https://github.com/cbs-code/cbscode-agent-windows) |
| **Engine for aarch64 (ARM)**, so lanes run on ARM machines | planned; the agent itself already installs on aarch64 |
| **Cloud machine**: lanes on a private machine run by CBSCode, with nothing installed | coming; not open |
| **Local MCP servers** (`cbscode-agent mcp`): tools you add on your own computer for your lanes | in the release but switched off until its independent reviews are done |
| **Two-model review** that lets T3 run under the *Automatic* preset | not part of the agent yet |
| **Phone apps** (iOS and Android) for chat, tasks and device-key approvals | coming; they ship together, after the web panel |
| **Improvement**: proposals for your own CI, rules, permissions, vault and budgets, applied only after approval | being built |
| **CBSCode Hosting** (each project in its own micro virtual machine, addresses under `cbscode.app`) and **domains** | closed beta for the CBSCode team only |
| **Continuing an imported Claude Code or Codex session** in the same client | being finished; imported lanes start from a summary today |
| **A stable release channel** | there is no stable release yet; beta is the only channel |

---

## 18. Repository layout

The folders below follow the agent's source tree. Each holds a short README saying what will live there. The layout
may still change with the first open-source release.

```text
.
├── agent/                  The agent
│   ├── cbscode_agent/      The agent itself: link client, local API, vault and broker, policy client,
│   │                       supervisor of the engine, workers, Git proxy, updater, command line
│   ├── packaging/          install.sh, systemd units, tarball build, release library (manifest,
│   │                       signing, verification), Docker mode (compose.yaml, agent image)
│   ├── engine/             The engine image's recipe and the code that renders its configuration
│   ├── plugin/             The guard plugin inside the engine: every tool call is checked before it runs
│   ├── mcp/                The engine's tool servers
│   ├── deploy_runner/      The image the agent runs provider deploy tools in
│   └── docs/               The command line reference, generated from the agent's own help
├── proto/                  Packages the agent shares with the control plane
│   ├── cbscode_link/       Transport and enrollment
│   ├── cbscode_mask/       Masking of secrets before anything leaves the machine
│   ├── cbscode_policy/     The policy engine: classification into tiers and decisions
│   └── cbscode_proto/      The link protocol and its message contracts
├── docs/                   Documentation and the README's images
├── tests/                  Tests (not part of the first publication)
└── .github/                Issue and pull request templates
```

Where to start reading once the code is here: what the installer changes as root (`agent/packaging/install.sh`,
`agent/packaging/systemd/`), what leaves your machine (`proto/cbscode_mask/`, the link client), what a tool call may do
(`proto/cbscode_policy/`, `agent/plugin/`), and what the engine container can reach (the firewall in
`agent/cbscode_agent/`).

---

## 19. Contributing

The code arrives with the first open-source release. Until then:

- **Issues are welcome**: questions about the agent, problems with an install, ideas. Use the issue templates. Do not
  put secrets, tokens, enrollment codes or private hostnames in an issue; the agent's `doctor --json` output is masked,
  but read it before you paste it.
- **Pull requests** can be opened once there is code to change. See [CONTRIBUTING.md](CONTRIBUTING.md).
- **Discussions** are open for questions and ideas.
- **Security issues** never go into a public issue: see the next section.

This repository is updated rarely: once per open-source release, not on every change.

---

## 20. Reporting a security issue

Write to **security@cbscode.com**. Please do not open a public issue for a vulnerability. How reports are handled is
on the [responsible disclosure page](https://cbscode.com/security/disclosure/), and the contact is also published at
[cbscode.com/.well-known/security.txt](https://cbscode.com/.well-known/security.txt). See [SECURITY.md](SECURITY.md).

---

## 21. License

SPDX-License-Identifier: Apache-2.0

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

Copyright 2026 CBSCode.

The license covers the content of this repository. CBSCode's hosted service is used under the
[CBSCode terms](https://cbscode.com/terms/). The license does not grant permission to use the CBSCode name or logo
(Apache License 2.0, section 6).
