# Agent guidance

- This is a collection of Lua utilities for reading, listing, and managing SMS through an OpenWRT modem service on `127.0.0.1:23000`.
- Scripts can read or delete messages and send modem AT commands. Do not run them against a modem or change destructive commands without explicit approval.
- Preserve the existing modem protocol, argument handling, and compatibility with the target OpenWRT/Lua environment.
- No automated test setup is present. Review Lua changes statically; use a Lua syntax check only if the matching interpreter is available, and do not install packages or contact the modem as a check.
