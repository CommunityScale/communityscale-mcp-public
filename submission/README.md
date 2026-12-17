# Submitting to the directories

Order of work:

1. Publish the privacy policy addition.
2. Test with the reviewer account as a custom connector in Claude and a custom MCP server in ChatGPT, using `test-prompts.md`.
3. Submit the connector with `claude-connector.md`.
4. Submit the plugin with `claude-plugin.md`.
5. Submit to ChatGPT with `chatgpt.md`.

Reviewer credentials are entered only in each directory's portal. They never go in this repository.

## What has changed on the server since

The answers in this folder and the manifest in `chatgpt/plugin.json` describe the server as it was first submitted: nine read-only data tools. The server now also offers every signed-in account `sendFeedback` and, since 2026-12-17, the Studio tools that build and edit dashboards. The repository's README lists them all.

These parts were written for nine read-only tools and are revised when a listing is next updated:

- `claude-connector.md`: the tool count and names in sections 2 and 8, the "reads or writes" answer in section 4, and the last paragraph of the description.
- `chatgpt/plugin.json`: the last paragraph of `longDescription`, and test cases for the Studio tools.
- `test-prompts.md`: prompts that use `sendFeedback` and the Studio tools.

`chatgpt/build_zip.py` packs every skill under `plugin/skills/`, so the next ChatGPT package includes `build-dashboards`.
