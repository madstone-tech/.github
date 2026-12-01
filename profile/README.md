# Madstone Tech

Developer and security tools that solve real problems — built in Go, designed for the terminal, and ready for AI assistants through MCP.

📚 **Documentation:** [docs.mdstn.dev](https://docs.mdstn.dev) — guides and references for Madstone products and open-source tools.

## Featured

**[ayida](https://github.com/madstone-tech/ayida)** — A compiler for software architecture. Describe a C4 model once in HCL, then build diagrams, markdown, a static site, graph queries, architecture diffs and changelogs from it. Includes an MCP server so assistants can query, validate and edit the model. *(Successor to [loko](https://github.com/madstone-tech/loko).)*

**[cipher-core](https://github.com/madstone-tech/cipher-core)** — The zero-knowledge encryption core of Madstone Cipher: X25519 + AES-256-GCM, a specified `.mdstn` container format, a public Go SDK, a CLI and an MCP server.

**[flint](https://github.com/madstone-tech/flint)** — Issue temporary Amazon Bedrock bearer tokens from any AWS profile (SSO, assume-role, static keys). Like `assume`, but for Bedrock API keys.

**[ogou](https://github.com/madstone-tech/ogou)** — HTTP load and smoke testing for APIs. Quick one-line runs or YAML scenarios with auth, captures, assertions, multi-phase load and CI-friendly thresholds.

## More tools

**[git-msg](https://github.com/madstone-tech/git-msg)** — AI-assisted commit messages with multi-provider LLM support (OpenAI, Anthropic, Gemini, Ollama), TUI review and git hook management.

**[mdstn-kb-mcp](https://github.com/madstone-tech/mdstn-kb-mcp)** — Knowledge management for humans and LLM agents, via CLI, TUI, HTTP API and MCP.

**[ason](https://github.com/madstone-tech/ason)** — Project scaffolding from Jinja2-style templates, with CLI automation and interactive prompts.

**[veve-cli](https://github.com/madstone-tech/veve-cli)** — Fast, themeable markdown-to-PDF converter.

**[madstone-devdocs](https://github.com/madstone-tech/madstone-devdocs)** — Neovim plugin for offline DevDocs documentation with Telescope integration.

## Install

Most tools ship through our [Homebrew tap](https://github.com/madstone-tech/homebrew-tap):

```bash
brew tap madstone-tech/tap
brew install --cask ayida     # also: mdstn-cipher, flint, git-msg
brew install ason             # also: veve-cli, kbvault
```

Install and usage guides for ayida, Cipher, ason, flint, git-msg and veve-cli are at [docs.mdstn.dev](https://docs.mdstn.dev).

## Stack

`Go` · `CLI/TUI` · `MCP` · `HCL` · `D2` · `Cryptography` · `AWS` · `Neovim/Lua`
