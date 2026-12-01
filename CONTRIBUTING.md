# Contributing

Issues and pull requests are welcome. For a security problem, follow [SECURITY.md](SECURITY.md) instead.

- A skill uses only the MCP server's tools, by their exact names, which `bin/verify` checks against the server. Each states its evidence and never a cause, quotes amounts as given, and changes nothing.
- Run `bin/verify`, and `claude plugin validate .` and `claude plugin validate plugins/costreveal`, before opening a pull request.
- Record the change under **Unreleased** in [CHANGELOG.md](CHANGELOG.md).

Contributions are licensed under the Apache License, Version 2.0.
