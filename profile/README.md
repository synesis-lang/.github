# Synesis

![Synesis: connect knowledge and computation. Knowledge sources (interviews, documents, articles, records) pass through Synesis (represent, validate, integrate) to target systems (graphs, ontologies, AI agents, data).](https://raw.githubusercontent.com/synesis-lang/synesis/main/.github/assets/synesis-banner.png)

Synesis is an open declarative language for knowledge produced by people or by AI. You declare
your project's rules; the compiler checks every representation against them and produces
traceable structures for analysis, graphs and AI applications.

**AI interprets. Synesis structures and validates.**

[Website](https://synesis-lang.org) · [Documentation](https://synesis-lang.org/en/) ·
[Documentação](https://synesis-lang.org/pt/) ·
[Get started](https://synesis-lang.org/en/tutorials/getting-started.html)

### Applied in research projects at three universities

| Project | Institution |
|---|---|
| [Face85](https://face85-web.srv1940185.hstgr.cloud): knowledge base of the Face85 project, at FACE/UFMG | Universidade Federal de Minas Gerais |
| [Digital fraud](https://onto-dash.daurora.inf.ufg.br/): literature on phishing and digital fraud, in concepts and relations | Universidade Federal de Goiás |
| [Social Acceptance](https://social-acceptance.srv1940185.hstgr.cloud): energy-transition technologies, with empirical evidence | Universidade de São Paulo |

### Start

- **With the assistant**: [synesis-skill](https://github.com/synesis-lang/synesis-skill) runs a
  project with you in OpenCode Desktop (any model, local included) or Claude.
- **By hand**: `pip install synesis`, then `synesis init` and `synesis compile project.synp`.

### Modules

| Module | Role |
|---|---|
| [synesis](https://github.com/synesis-lang/synesis) | **Compiler**: validates a project against its template and exports JSON, CSV, Excel, Alpaca, OKF and SKOS |
| [synesis-coder](https://github.com/synesis-lang/synesis-coder) | **Coder**: method-guided AI extraction; agents drive it over MCP |
| [synesis-skill](https://github.com/synesis-lang/synesis-skill) | **Skill**: the assistant, in Claude or OpenCode |
| [synesis-graph](https://github.com/synesis-lang/synesis-graph) | **Graph**: the knowledge in graph databases, for queries, metrics and AI agents |
| [synesis-vscode](https://github.com/synesis-lang/synesis-vscode) | **Explorer**: VS Code extension for editing, validation and conceptual navigation |
| [synesis-lsp](https://github.com/synesis-lang/synesis-lsp) | **LSP**: the compiler's diagnostics in any editor |
| [synesis-help](https://github.com/synesis-lang/synesis-help) | **Help**: offline language reference for people and agents |
| [zotero-synesis-export](https://github.com/synesis-lang/zotero-synesis-export) | **Zotero**: sources, highlights and notes enter the project |
| [case-studies](https://github.com/synesis-lang/case-studies) | Example projects from education, sociology and theology |

Formal conformity is not epistemic validity: a compiled project can still hold a mistaken
interpretation. Synesis makes it explicit, structured and auditable.

Open source. The compiler, coder, graph, LSP and help are AGPL-3.0-only with an exception that leaves
your data and outputs free; the assistant is Apache-2.0; the VS Code and Zotero extensions are MIT.
