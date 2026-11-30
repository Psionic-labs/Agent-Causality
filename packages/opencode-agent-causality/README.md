# Agent-Causality for OpenCode

`@psionic-labs/opencode-agent-causality` captures events from OpenCode and
forwards them to the Agent-Causality receiver. Use this walkthrough to test
Agent-Causality on a real coding-agent session. It exercises capture, SQLite
persistence, and inspection in the Visual DAG Explorer.
[OpenCode benchmark](https://github.com/Psionic-labs/Agent-Causality/blob/main/benchmark/results/opencode/opencode.md)

[Website](https://psionic-labs.github.io/Agent-Causality/) ·
[Video walkthrough](https://www.youtube.com/watch?v=bogmzYe9Hzs) ·
[Full Agent-Causality guide](https://github.com/Psionic-labs/Agent-Causality#readme)

## Install both packages

For the full live OpenCode workflow using published packages, install both.

| Package | What it provides |
| --- | --- |
| [`@psionic-labs/opencode-agent-causality` on npm](https://www.npmjs.com/package/@psionic-labs/opencode-agent-causality) | Captures and forwards OpenCode events. OpenCode installs it from your project configuration. |
| [`agent-causality` on PyPI](https://pypi.org/project/agent-causality/) | Receives events, stores them in SQLite, and provides the CLI and Explorer. |

Use Python 3.11 or later and OpenCode 1.19.0, the version used for the live
benchmark. The plugin uses the OpenCode V1 API.
[OpenCode V1 plugin guide](https://opencode.ai/v1/docs/plugins/#from-npm)

```bash
python -m pip install agent-causality
```

Add the npm package to the `plugin` array in your project's `opencode.json`.
Keep any existing entries. OpenCode installs the package when it starts.

```json
{
  "plugin": ["@psionic-labs/opencode-agent-causality"]
}
```

Connect a model provider with `/connect` and pick a model with `/models` in
OpenCode. You can also pass `--model PROVIDER/MODEL` to `opencode run`.
[OpenCode V1 provider setup](https://opencode.ai/v1/docs/providers/)

## Capture an OpenCode session

1. Start the receiver from the project directory.

   ```bash
   causality-opencode-ingest --db .causality/opencode.db
   ```

2. In another terminal, run this task from the same Git project.

   ```bash
   opencode run "Run git status --short and summarize the result. Do not edit any files."
   ```

3. From the project directory, open the receiver's SQLite file in the Explorer.

   ```bash
   causality-explorer --db .causality/opencode.db
   ```

Open <http://127.0.0.1:8766>. Select the session and use **Timeline** to
find the tool call and result. Select either event to inspect its command
or output. In **Graph**, follow the recorded parent links. Use **Evidence**
to inspect the tool calls and results in the displayed slice.

Reuse the database to append runs or choose a fresh path for one run per
file. Restart the Explorer to read events recorded after it started.
For an offline walkthrough, run `causality-explorer` on its own to open
the bundled test, edit, and retry trace.
[Explorer controls and analysis tabs](https://github.com/Psionic-labs/Agent-Causality#tour-the-explorer)

![The Visual DAG Explorer shows the event graph and inspector](https://raw.githubusercontent.com/Psionic-labs/Agent-Causality/main/docs/media/explorer-night-desk.gif)

## What the plugin captures

The plugin forwards OpenCode's event stream and tool, permission, command,
and chat hooks. The receiver records tool calls and results by call ID,
keeps declared parent links, and tracks recognized file reads after writes.
It redacts recognized secrets before storing the events.

In the committed live benchmark, five sessions met the minimum event
counts for each scored class. The recorded dependency slices had a mean
cause recall of 0.30. These scores measure the captured evidence for those
tasks. Replay of an input substitution requires an instrumented decision
with a registered evaluator.
[Benchmark results and scoring](https://github.com/Psionic-labs/Agent-Causality/blob/main/benchmark/results/opencode/opencode.md)

## Configure capture

Use `--db`, `--host`, and `--port` to configure the receiver. Set the following
variables in the terminal that launches OpenCode.

| Environment variable | Default | Use |
| --- | --- | --- |
| `CAUSALITY_OPENCODE_INGEST_URL` | `http://127.0.0.1:8765/v1/opencode/events` | Set the full receiver URL when you change its address or port. |
| `CAUSALITY_OPENCODE_INGEST_TIMEOUT_MS` | `5000` | Set the timeout for each request in milliseconds. |
| `CAUSALITY_OPENCODE_BATCH_MAX` | `25` | Set the maximum envelopes per request. |
| `CAUSALITY_OPENCODE_LOG_TELEMETRY_FAILURES` | Unset | Set to `1` or `true` to show delivery warnings. |
| `CAUSALITY_OPENCODE_INGEST_TOKEN` | Unset | Send a Bearer header to a receiver or proxy that uses it. The bundled receiver is a local, unauthenticated service. |

The plugin retries each batch up to three attempts and can buffer up to
256 events. OpenCode can continue if capture fails. If a session is missing,
check the receiver URL, confirm both commands use the same database file,
and enable delivery warnings.
[OpenCode adapter reference](https://github.com/Psionic-labs/Agent-Causality/blob/main/docs/opencode.md)

## Further reading

- [Full guide for the SDK, CLI, LangGraph, replay, and benchmarks](https://github.com/Psionic-labs/Agent-Causality#readme)
- [AGPL-3.0-only license and commercial licensing](https://github.com/Psionic-labs/Agent-Causality/blob/main/LICENSING.md)
