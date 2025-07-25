## Links

[OpenAI: Build & Use MCP Service using FastMCP](https://platform.openai.com/docs/mcp)
- It's not at all clear that FastMCP is useful for building a server. Mostly client code.
- Their example server code does run, out-of-the-box. But lots of pain doing basic client/server testing with getting basic handshaking working.
- Using ChatGPT to write a FastMCP server is basically a waste of time. Even if you give it all the pydocs as an upload text document.

[JENNER As Open AI Assistant?](https://platform.openai.com/storage/vector_stores/vs_6825096f497081919f9e5900e442dd85)
- Initial experiments show very poor results.

[Some official docs on querying existing third party remote servers](https://platform.openai.com/docs/guides/tools-remote-mcp)

Langchain Homebrew
- Making a RAG that consumes the laser.pdf and answers questions gives massively different results depending on which GPT model you specify. Some models actually result in "the docs don't have any information bout LASER"! This is using langchain code I've been using successfully for years as a basic RAG tool. 4o does produces plausible code. Haven't done any real experiments on non-default vector stores or chunking settings, temperature, etc.

[gitmcp](https://gitmcp.io)
- Quick experiment using the click-and-go website produced a basically useless tool.

[MCP-Pack Experiment (Katherine)](https://github.com/InstituteforDiseaseModeling/mcp-pack)


[AWS MCP List](https://github.com/awslabs/mcp)
- Seems to show Amazon going all-in on MCP.