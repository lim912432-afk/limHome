# AGENTS.md

## Cursor Cloud specific instructions

As of this writing, this repository (`limHome`) is a **placeholder**: it contains
only `README.md` and has no application code, dependency manifests, services, or
build/lint/test tooling.

- **Nothing to install/build/run/test yet.** There is no package manager, no
  service to start, and no tests to run. The startup update script is
  intentionally a no-op until a real stack is added.
- **When code is added**, update the environment update script (via the Cursor
  Cloud environment setup) to install dependencies for the chosen stack (for
  example `npm install`, `pip install -r requirements.txt`, `go mod download`,
  etc.), and replace this section with the actual services, ports, and
  lint/test/build/run commands.
- The VM currently provides Node `v22`, Python `3.12`, Go `1.22`, and Java `21`,
  so most common stacks can be supported without extra system dependencies.
