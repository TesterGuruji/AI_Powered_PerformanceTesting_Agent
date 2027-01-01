# MCP HAR capability check

Before running a scenario, inspect the tools exposed by the connected nodriver MCP server.

## Required capability
A suitable tool must explicitly support all of the following:
- Start or configure HAR recording for a browser context/session.
- Associate the recording with the current scenario's browser activity.
- Stop/finalize and export the recording to a local file or return file bytes that can be saved locally.

## Playwright MCP caution
Do not infer HAR support merely because a server is named Playwright MCP or exposes browser navigation, click, fill, screenshot, or network inspection tools. Check the actual tool descriptions and input schemas available in the current session.

If no connected tool documents HAR recording/export, stop before executing scenarios and explain that browser automation is available but genuine HAR export is not. Ask the user to connect a HAR-capable MCP integration or provide an approved capture mechanism. Do not write a Playwright script as a workaround unless the user explicitly changes the requirement.

## Capture isolation
Use one recording per scenario. Prefer a clean context or a cleared recording boundary between scenarios. If the tool cannot isolate scenario traffic, explain the limitation and do not label a mixed-session file as a scenario-specific HAR.
