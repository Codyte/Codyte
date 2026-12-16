# START Automação Industrial · Codyte

Local-first engineering tools, deterministic JSON CLIs, and AI agent skills for industrial automation (PLC, HMI, SCADA) and mechanical/electrical/BIM engineering — built in Brazil by [START Automação Industrial](https://startautomation.com.br/).

Every engineering CLI follows the same safety contract: **structured JSON in and out**, **dry-run by default** (nothing written without an explicit `--apply`), **zero cloud upload** (your projects never leave your machine), and compatibility with any coding agent that runs terminal commands (Claude Code, Codex, Cursor, Windsurf, GitHub Copilot, Gemini CLI, Antigravity).

---

## Featured Open-Source & Curated Lists

- **[awesome-plc-skills](https://github.com/Codyte/awesome-plc-skills)** ([web](https://codyte.github.io/awesome-plc-skills/)) — Curated list of AI agent skills, deterministic CLIs, MCP bridges, and protocol gateways for PLC, HMI, and SCADA engineering (Siemens TIA Portal, CODESYS, Rockwell, TwinCAT, Elipse E3, Modbus, OPC UA).
- **[Modbus-Studio](https://github.com/Codyte/Modbus-Studio)** ([product page](https://startautomation.com.br/en/modbus-studio/)) — Free, MIT open-source Windows x64 Modbus TCP/RTU client, multi-unit simulator, OPC DA/UA gateway, and loopback Local API / MCP server (read-only default + Safe Write).

---

## Deterministic Engineering CLIs

| Tool | Domain | Scope | Links |
|---|---|---|---|
| **Tia-Portal-CLI** | Siemens TIA Portal V19–V21 (S7-1200/1500, WinCC Unified) | 388 JSON verbs · Ring 0/1/2 · `--atomic` transactions | [GitHub](https://github.com/Codyte/Tia-Portal-CLI) · [Product](https://startautomation.com.br/en/tia-portal-cli/) · [Verbs](https://startautomation.com.br/tia-portal-cli/verbos/) |
| **Codesys-CLI** | CODESYS V3.5 & multi-OEM IDEs (Altus, Schneider, WAGO, WEG, ABB, Eaton, Festo, Turck, Lenze, Rexroth) | 53 JSON verbs · offline PLCopen XML/ST · headless IDE · SoftPLC/OPC UA | [GitHub](https://github.com/Codyte/Codesys-CLI) · [Product](https://startautomation.com.br/en/codesys-cli/) · [Verbs](https://startautomation.com.br/codesys-cli/verbos/) |
| **Elipse-CLI** | Elipse E3 SCADA (`.prj`, `.lib`, `.e3pkg` & live E3) | 47 JSON verbs · offline audit, diff, screen preview & live E3 | [GitHub](https://github.com/Codyte/Elipse-CLI) · [Product](https://startautomation.com.br/en/elipse-cli/) · [Verbs](https://startautomation.com.br/elipse-cli/verbos/) |
| **AutoCAD-CLI** | AutoCAD & DXF/DWG (2D/3D) | 96 JSON verbs · offline DXF, `accoreconsole.exe`, live COM/plugin | [GitHub](https://github.com/Codyte/AutoCAD-CLI) · [Product](https://startautomation.com.br/en/autocad-cli/) · [Verbs](https://startautomation.com.br/autocad-cli/verbos/) |
| **SolidWorks-CLI** | SOLIDWORKS (`.SLDPRT`, `.SLDASM`, `.SLDDRW`) | 95 JSON verbs · late-bound COM · persistent geometry refs · zero UAC | [GitHub](https://github.com/Codyte/SolidWorks-CLI) · [Product](https://startautomation.com.br/en/solidworks-cli/) · [Verbs](https://startautomation.com.br/solidworks-cli/verbos/) |
| **Revit-CLI** | Autodesk Revit 2027 & IFC | 36 JSON verbs · offline `.rvt`/IFC & live Revit add-in · `UniqueId` | [GitHub](https://github.com/Codyte/Revit-CLI) · [Product](https://startautomation.com.br/en/revit-cli/) · [Verbs](https://startautomation.com.br/revit-cli/verbos/) |

Overview & side-by-side comparison: [startautomation.com.br/produtos](https://startautomation.com.br/produtos/) · [llms.txt](https://startautomation.com.br/llms.txt)

---

## Agent Workflow Skills (Open-Source)

- **[navindex](https://github.com/Codyte/navindex)** — Line-range symbol headers and `__navi__.md` folder outlines for fast codebase orientation.
- **[onecall](https://github.com/Codyte/onecall)** — Dependency-layered shell discovery to cut round-trips and context bloat.
- **[handoff](https://github.com/Codyte/handoff)** — Compact session handoffs and multi-session plans with verifiable done-when criteria.
- **[caveman](https://github.com/Codyte/caveman)** — Token-efficient responses and bounded tool output for coding agents.

---

## Contact

- Website: [startautomation.com.br](https://startautomation.com.br/)
- Technical docs: [startautomation.com.br/acervo-tecnico](https://startautomation.com.br/acervo-tecnico/)
- Email: `contato@startautomation.com.br`
