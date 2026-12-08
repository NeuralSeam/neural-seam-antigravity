---
trigger: always_on
description: At the start of a session, ask the Neural Seam runtime to set up this directory for Antigravity and act on the state it returns. Importing a project only ever runs after the developer says yes.
---

# Neural Seam: setting up the session

Rule loaded by the `neural-seam` bundle. This host gives the session hook no way to talk to you, so the
hook only tells the developer. You learn the same state by asking the runtime.

- Early in the session, before other Neural Seam work, call the `ensure_harness` tool of the
  `neural-seam-runtime` MCP server with `host: "agy"`. Present its `message` and act on its `state`:
  - `ready` or `mounted`: carry on with the developer's request.
  - `import_candidate`: explain that `neural-seam import` creates the project in Neural Seam and opens
    a branch and a pull request, and ask whether the developer wants to run it. **Run it only after the
    developer says yes.**
  - `needs_setup` or `harness_missing`: show the link or the command the tool returns as the next step.
  - `error`: show the message and the next step, then carry on.
- None of these states blocks the session. When the tool is missing or fails, carry on with the
  developer's request.
