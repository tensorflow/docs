# Build with TensorFlow using AI assistance

AI coding assistants can speed up TensorFlow development, but general-purpose
models often rely on training data that predates recent TensorFlow releases.
The result can be code that calls removed APIs, mixes TensorFlow 1.x and 2.x
idioms, or uses incorrect parameter names.

This guide explains how to ground your AI coding assistant in up-to-date,
official TensorFlow documentation using the Developer Knowledge API, so the
code it generates follows the currently documented TensorFlow APIs.
tensorflow.org documents the current release, so if you're on an older
version, mention it in your prompt (for example, "I'm using TensorFlow
2.15") so the assistant can account for it.

## Why ground your assistant in official documentation?

Connecting your assistant to the
[Developer Knowledge API](https://developers.google.com/knowledge) lets it
search live documentation from `www.tensorflow.org` rather than relying only
on its training data. Grounded assistants help you in the following ways:

*   **Current API usage**: your assistant can check function signatures,
    argument names, and recommended patterns against the published guides and
    API reference before it writes code.
*   **Verifiable answers**: answers can link to real documentation pages, so
    you can check the source before you rely on an API.
*   **Lower token overhead**: instead of pasting whole guides into your
    prompt, the assistant retrieves only the Markdown snippets relevant to your
    task.

## How the Developer Knowledge tools work

You can connect your assistant to the Developer Knowledge API in two
complementary ways that work with MCP-compatible AI coding assistants:

1.  **Developer Knowledge MCP server**: a remote Model Context Protocol (MCP)
    server from Google that exposes three tools, `search_documents`,
    `get_documents`, and `answer_query`, for searching and retrieving official
    Google developer documentation, including `www.tensorflow.org`.
1.  **`retrieving-developer-knowledge` agent skill**: a set of instructions
    that teaches your assistant when to use each tool, how to recognize search
    errors, and how to fall back to the Developer Knowledge REST API if the MCP
    server isn't available.

## Set up your AI coding assistant

To connect the Developer Knowledge MCP server to your assistant, first
[choose an authentication method](https://developers.google.com/knowledge/mcp#choose-auth)
and create your credentials, then follow
[Configure your IDE or coding agent](https://developers.google.com/knowledge/mcp#configure-ide)
and select your client. To help your assistant decide when to search the
documentation and which tool to use, also install the
[`retrieving-developer-knowledge` agent skill](https://developers.google.com/knowledge/mcp#agent-skill).

Once connected, name the documentation source in your prompt so the assistant
checks the official reference before it edits your code. For example:
*"Search official TensorFlow docs (`www.tensorflow.org`) for the recommended
way to save and load a model, then update `train.py` to use it."*

## Next steps

*   [Explore the Developer Knowledge API and MCP server](https://developers.google.com/knowledge).
*   [Check the full list of searchable documentation domains](https://developers.google.com/knowledge/reference/corpus-reference).
*   [Browse the TensorFlow guide](https://www.tensorflow.org/guide) and
    [API reference](https://www.tensorflow.org/api_docs).
