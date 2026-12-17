# Contributing

Thank you for your interest in the CBSCode agent for Linux.

## The state of this repository

The source code is not published yet. It arrives with the first open-source release, in one commit. This repository
is updated rarely: once per open-source release, not on every change. Until then, the most useful contributions are:

- **Issues**: a problem with an install or an update, a question about how something works, a gap in the
  documentation. Use the issue templates.
- **Ideas**: open a discussion or a feature request.

## Before you post

- **Never post secrets**: no API keys, tokens, passwords, enrollment tokens, import tickets, private keys or private
  host names. Output of `cbscode-agent doctor --json` and `cbscode-agent logs` is masked by the agent, but read it
  before you paste it.
- **Security problems go to security@cbscode.com**, never to a public issue. See [SECURITY.md](SECURITY.md).
- Problems with your organization, plan or billing go to **support@cbscode.com**: those are about the hosted service,
  not this code.

## Pull requests (once the code is here)

- Keep a pull request to one change, and say why it is needed.
- Every fix and feature comes with a test that fails without it.
- Every text a user sees exists in English and Turkish.
- Changes to what runs as root, to the policy, the vault, masking, the firewall or release verification get a
  careful review; describe in the pull request exactly what changes for a machine's security.
- Commits carry no generated attribution lines.

## License of contributions

Contributions are under Apache-2.0: by submitting a contribution you agree that it is licensed under the Apache
License, Version 2.0, as described in section 5 of the [LICENSE](LICENSE).

## Code of conduct

This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
