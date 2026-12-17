# Security policy

## Reporting a vulnerability

Write to **security@cbscode.com**. Please do not open a public issue, discussion or pull request for a vulnerability.

How reports are handled (what is in scope, what to send, what we ask of you and what you can expect from us) is on the
[responsible disclosure page](https://cbscode.com/security/disclosure/). There is no paid bug bounty. The contact is also published at
[cbscode.com/.well-known/security.txt](https://cbscode.com/.well-known/security.txt). Reports in English or Turkish are welcome.

Please include:

- what is affected (the agent, its installer, an update, the engine, the panel) and its version
  (`cbscode-agent --version` on a Linux machine);
- the steps to reproduce, and what an attacker gains;
- whether you have shared the issue with anyone else.

Never include real secrets, enrollment tokens or other people's data in a report.

## Scope

This repository is for the CBSCode agent for Linux. Vulnerabilities in CBSCode's hosted service (cbscode.com, app.cbscode.com and the
other cbscode.com hosts) are reported to the same address.

## Supported versions

Only the newest release of a channel receives fixes. A security release reaches every machine that takes updates, and
overrides a pinned version once its deadline has passed.

## What the product promises, and where it stops

How the agent protects your machine, your secrets and your approvals, and the limits of each protection, are described
plainly at [cbscode.com/security](https://cbscode.com/security/).
