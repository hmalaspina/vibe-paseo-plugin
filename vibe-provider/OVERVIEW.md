# Mistral Vibe provider

This plugin adds Mistral Vibe, the open source coding agent by Mistral, as an
agent provider in Paseo. A Paseo agent created with the "vibe" provider runs a
real Vibe session in your workspace: same models, same approval policies, same
project context (AGENTS.md, skills) as the Vibe CLI.

It talks to Vibe through its native vibe-app-server protocol, the same
JSON-RPC over stdio surface the Mistral desktop app uses. Sessions stream
live, changes apply mid-session, and approvals surface in Paseo. It does not
shell out through a one-shot programmatic mode.

## Setup

Paseo daemon 0.17.3 or newer, and Mistral Vibe 3.1 or newer. Vibe must be
reachable by the daemon: on its PATH, in uv's tool directory
(~/.local/bin), or through an absolute path set as the provider command in
Paseo settings. A Mistral API key must reach the daemon's environment as
MISTRAL_API_KEY, or a signed-in Vibe profile. Status shows a diagnostic when
the key is missing.

## Capabilities

Sessions support message, command, image, and steering prompts; subagents; MCP
servers; permission approvals and preapproval policies; usage metrics;
configuration changes; conversation rewind; archive and unarchive; and import
of existing Vibe sessions. When a prompt carries an output schema, the turn
must end with a schema-validated structured answer, published on the timeline
for orchestrators.

## Known limits

One app-server process serves one conversation. File-only rewind is not
supported: Vibe cannot restore files without truncating the conversation, so
conversation and combined rewind are offered instead. Plugin-rendered timeline
items are not negotiated. Telemetry stays off and the plugin never writes to
your Vibe config.
