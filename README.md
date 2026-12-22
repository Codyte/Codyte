# START Automação Industrial · Codyte

Local-first engineering tools, deterministic JSON CLIs (**774 verbs across 7 commercial tools**), free MIT utilities, and AI agent skills for industrial automation (PLC, HMI, SCADA) and electrical/mechanical/BIM engineering — built in Brazil by [START Automação Industrial](https://startautomation.com.br/).

Every engineering CLI follows the same safety contract: **structured JSON in and out** (`<= 9.5 KB` token-safe output), **dry-run by default** (nothing written without explicit `--apply`), **zero cloud upload** (projects stay local), and compatibility with any coding agent that runs terminal commands (Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, Gemini CLI, Antigravity).

> Ecosystem map & architecture: [startautomation.com.br/ecossistema/](https://startautomation.com.br/ecossistema/) · Agent index: [startautomation.com.br/llms.txt](https://startautomation.com.br/llms.txt)

---

## 7 Commercial Engineering CLIs (774 JSON Verbs)

| Tool | Domain | Verbs & Scope | Links |
|---|---|---|---|
| **Tia-Portal-CLI** | Siemens TIA Portal V19–V21 (S7-1200/1500, WinCC Unified) | **392** JSON verbs · Ring 0 offline XML/rules QA, Ring 1 Openness `--atomic`, Ring 2 PLCSIM | [GitHub](https://github.com/Codyte/Tia-Portal-CLI) · [Product](https://startautomation.com.br/en/tia-portal-cli/) · [Verbs](https://startautomation.com.br/tia-portal-cli/verbos/) |
| **AutoCAD-CLI** | AutoCAD & DXF/DWG (2D/3D) | **98** JSON verbs · Ring 0 offline DXF/I/O cross-audit, Ring 1A live COM/plugin, Ring 1B `accoreconsole` | [GitHub](https://github.com/Codyte/AutoCAD-CLI) · [Product](https://startautomation.com.br/en/autocad-cli/) · [Verbs](https://startautomation.com.br/autocad-cli/verbos/) |
| **SolidWorks-CLI** | SOLIDWORKS (`.SLDPRT`, `.SLDASM`, `.SLDDRW`) | **97** JSON verbs · late-bound COM, rules QA, BOM, drawings, headless PNG previews, zero UAC | [GitHub](https://github.com/Codyte/SolidWorks-CLI) · [Product](https://startautomation.com.br/en/solidworks-cli/) · [Verbs](https://startautomation.com.br/solidworks-cli/verbos/) |
| **Codesys-CLI** | CODESYS V3.5 & multi-OEM IDEs (Altus, Schneider, WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze, Rexroth) | **55** JSON verbs · offline PLCopen XML/ST, headless IDE scripting, SoftPLC/OPC UA, `io-manifest/v1` | [GitHub](https://github.com/Codyte/Codesys-CLI) · [Product](https://startautomation.com.br/en/codesys-cli/) · [Verbs](https://startautomation.com.br/codesys-cli/verbos/) |
| **Elipse-CLI** | Elipse E3 SCADA (`.prj`, `.lib`, `.e3pkg` & live E3) | **50** JSON verbs · offline spec-build, alarms, drivers, I/O cross-audit, screen preview | [GitHub](https://github.com/Codyte/Elipse-CLI) · [Product](https://startautomation.com.br/en/elipse-cli/) · [Verbs](https://startautomation.com.br/elipse-cli/verbos/) |
| **Eplan-CLI** | EPLAN Electric P8 & Pro Panel (`.elk`, `.edb`, `.zw1`, `.ema`, `.edz`) | **42** JSON verbs · offline Ring-0 parsing, QA rules, `io-manifest/v1`, live Ring-1 bridge | [GitHub](https://github.com/Codyte/Eplan-CLI) · [Product](https://startautomation.com.br/eplan-cli/) · [Verbs](https://startautomation.com.br/eplan-cli/verbos/) |
| **Revit-CLI** | Autodesk Revit 2027 & IFC | **40** JSON verbs · offline `.rvt`/`.rfa`/`.ifc` inspection, BMS export, live Revit add-in (`UniqueId`) | [GitHub](https://github.com/Codyte/Revit-CLI) · [Product](https://startautomation.com.br/en/revit-cli/) · [Verbs](https://startautomation.com.br/revit-cli/verbos/) |

Overview & side-by-side comparison: [startautomation.com.br/produtos/](https://startautomation.com.br/produtos/) · [startautomation.com.br/ecossistema/](https://startautomation.com.br/ecossistema/)

---

## 3 Free Open-Source Engineering Tools (MIT)

- **[codyte-cli](https://github.com/Codyte/codyte-cli)** — Free CLI Hub to detect installed engineering suites, install/update/license START CLIs, sync skills, and expose the local MCP Gateway.
- **[proj-cli](https://github.com/Codyte/proj-cli)** — Free offline engineering document indexer (PDF including AutoCAD SHX text + OCR fallback, Excel `.xlsx`/`.xlsm`, DOCX, DWG) with local SQLite + FTS5 search and **Offline 2D Explorer** (`proj report --with-crops`).
- **[Modbus-Studio](https://github.com/Codyte/Modbus-Studio)** ([product page](https://startautomation.com.br/en/modbus-studio/)) — Free Windows x64 Modbus TCP/RTU client, multi-unit simulator, OPC DA/UA gateway, and loopback Local API / MCP server (read-only default + Safe Write).

---

## 3 Open-Source AI Agent Skills

- **[onecall](https://github.com/Codyte/onecall)** — Dependency-layered shell discovery to cut round-trips and keep tool stdout bounded (`<= 9.5 KB`).
- **[navindex](https://github.com/Codyte/navindex)** — Line-range symbol headers and `__navi__.md` folder outlines for single-read codebase orientation.
- **[handoff](https://github.com/Codyte/handoff)** — Compact session handoffs and multi-session plans with verifiable done-when criteria.

---

## Links & Contact

- Ecosystem: [startautomation.com.br/ecossistema/](https://startautomation.com.br/ecossistema/)
- Products: [startautomation.com.br/produtos/](https://startautomation.com.br/produtos/)
- Technical docs: [startautomation.com.br/acervo-tecnico/](https://startautomation.com.br/acervo-tecnico/)
- Agent map: [startautomation.com.br/llms.txt](https://startautomation.com.br/llms.txt)
- Email: `contato@startautomation.com.br`
