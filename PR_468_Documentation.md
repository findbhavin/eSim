# PR #468 — eSim RAG Bot Enhancements (by Harvi-2215)

**Repo:** FOSSEE/eSim | **Status:** Open | **PR Author:** Harvi-2215
**Date Documented:** 2026-03-09

---

## Summary

This PR integrates a full **RAG (Retrieval-Augmented Generation) based AI chatbot** ("eSim Copilot") into the eSim EDA tool. It merges work from two prior branches (HARIOM-BEEP, eSim Copilot Dev) and adds 5 new enhancements co-authored by Harvi-2215.

**Total Commits:** 37 | **PR Link:** https://github.com/FOSSEE/eSim/pull/468

---

## Files Changed

### Config & Build

| File | Change | Description |
|------|--------|-------------|
| `.gitattributes` | Added | LF line endings for shell scripts |
| `.gitignore` | Modified | Ignores `dist/` and local deploy scripts |
| `requirements.txt` | Modified | Added AI/ML/chatbot libraries |
| `requirements-copilot.txt` | Added | Dedicated chatbot dependency list |

### Documentation

| File | Change | Description |
|------|--------|-------------|
| `README_CHATBOT.md` | Added | Chatbot setup and usage guide |
| `CHATBOT_ENHANCEMENT_PROPOSAL.md` | Added | Architecture roadmap and feature gaps |
| `SESSION_SUMMARY.md` | Added | Comprehensive guide of all implementation items |
| `DEPLOY_UBUNTU.md` | Added | Ubuntu deployment instructions |
| `PULL_REQUEST_GUIDE.md` | Added | Fork/push/PR workflow guide (Harvi-2215) |
| `images/chatbot.png` | Added | Chatbot UI screenshot |

### Scripts

| File | Change | Description |
|------|--------|-------------|
| `scripts/setup_copilot_ubuntu.sh` | Added | Ubuntu setup automation |
| `scripts/launch_esim.sh` | Added | eSim launcher shell script |
| `scripts/test_copilot_enhancements.py` | Added | Python test suite |
| `scripts/test_copilot_enhancements.sh` | Added | Shell test runner |
| `scripts/deploy_to_vm.ps1.example` | Added | PowerShell VM deploy example |
| `scripts/zip_for_vm.ps1` | Added | PowerShell packaging utility |
| `scripts/README_TESTS.md` | Added | Testing documentation |

### New Chatbot Module (`src/chatbot/`)

| File | Description |
|------|-------------|
| `__init__.py` | Package init with core imports |
| `chatbot_core.py` | Question routing, classification, response handling |
| `knowledge_base.py` | ChromaDB vector store with RAG and relevance thresholds |
| `ollama_runner.py` | Ollama API wrapper for text/embedding models |
| `error_solutions.py` | Error pattern → fix mapping |
| `image_handler.py` | PaddleOCR + MiniCPM-V vision analysis |
| `stt_handler.py` | Vosk-based offline speech-to-text |

### Frontend Integration (`src/frontEnd/`)

| File | Change | Description |
|------|--------|-------------|
| `Application.py` | Modified | Toolbar button + error signal handling for chatbot |
| `DockArea.py` | Modified | Creates chatbot dock widget |
| `Chatbot.py` | Added/Modified | Dockable chat UI with FACT-based netlist analysis |
| `ProjectExplorer.py` | Modified | "Analyze this Netlist" context menu item |
| `TerminalUi.py` | Modified | Terminal UI adjustments |
| `Workspace.py` | Modified | Workspace integration fixes |
| `manual/esim_netlist_analysis_output_contract.txt` | Added | Netlist analysis I/O spec |

### Other

| File | Change | Description |
|------|--------|-------------|
| `src/ingest.py` | Added | Document ingestion for knowledge base population |
| `src/manuals/esim_netlist_analysis_output_contract.txt` | Added | Bundled netlist validation contract |

---

## Commits Directly by Harvi-2215

| # | Commit | Details |
|---|--------|---------|
| 36 | Add PR guide with fork/push/PR instructions | Added `PULL_REQUEST_GUIDE.md` |
| 37 | Add 5 enhancements: one-click fix, batch analysis, model settings, real-time hints | Major feature additions (see below) |

### 5 Enhancements Added in Commit 37

1. **One-click netlist fixing** — Auto-detects and applies common netlist corrections
2. **Batch analysis** — Processes multiple netlists/images without UI blocking
3. **Model selection settings** — Configurable text and vision models, persisted to local config
4. **Real-time KiCad hints** — Detects floating nodes, missing models, and grounding issues every 30 seconds
5. **Copy button** — Copy chatbot responses to clipboard

---

## All Commits by Author

| Author | Date Range | Commit Count | Focus Area |
|--------|------------|-------------|------------|
| HARIOM-BEEP | Jan 7–17, 2026 | 21 | Core chatbot module, frontend integration, RAG, knowledge base |
| eSim Copilot Dev | Mar 3, 2026 | 7 | Ubuntu support, STT, ChromaDB path fix, session summary, netlist contract |
| Harvi-2215 & Claude | Mar 6, 2026 | 2 | PR guide + 5 new enhancements |

### Commit Log (Chronological)

#### Jan 7, 2026 — HARIOM-BEEP
1. Refactor Application.py and integrate chatbot features
2. Refactor DockArea.py for chatbot integration
3. Enhance ProjectExplorer with netlist analysis
4. Refactor redoSimulation method to simplify logic
5. Create documentation for eSim netlist analysis
6. Create eSim netlist analysis output contract
7. Initialize eSim Chatbot package with core imports
8. Add core functionality for eSim Copilot
9. Add files via upload
10. Revise eSim netlist analysis output contract

#### Jan 10, 2026 — HARIOM-BEEP
11. Add files via upload
12. Merge branch 'FOSSEE:master' into master

#### Jan 14, 2026 — HARIOM-BEEP
13. Add files via upload

#### Jan 16–17, 2026 — HARIOM-BEEP
14. Add files via upload
15. Fix import statement for browse_path module
16. Create README for eSim Copilot project
17. Add new libraries to requirements.txt for chatbot
18. Add files via upload
19. Change section splitting method in knowledge_base.py
20. Add ingest manuals section to README
21. Delete src/chatbot/setup_chatbot.py
22. Change default text model to qwen2.5:3b
23. Update eSim reference manual with new sections
24. Remove extra quotation marks in manual
25. Update README with paddlepaddle installation command
26. Fix case sensitivity in Python script command
27. Enhance response handling with RAG and topic detection
28. Revise README with updated dependencies and setup

#### Mar 3, 2026 — eSim Copilot Dev
29. Chatbot Enhancements: Ubuntu deployment support, optional STT, ChromaDB path fix
30. Chatbot Enhancements: Ubuntu deployment, hdlparse fix, Workspace.py fix, launch script
31. Session Summary: comprehensive guide
32. Add Chatbot Enhancement Proposal, update Session Summary
33. Merge Hariom's branch into enhancements
34. Merge Chatbot Enhancements into main branch
35. Copilot enhancements: RAG threshold, netlist contract, PaddleOCR, copy button

#### Mar 6, 2026 — Harvi-2215 & Claude
36. Add PR guide with fork/push/PR instructions
37. Add 5 enhancements: one-click fix, batch analysis, model settings, real-time hints

---

## Key Technical Highlights

- **ChromaDB** used as vector store for semantic document retrieval
- **Ollama** as local LLM backend (default model: `qwen2.5:3b`)
- **PaddleOCR + MiniCPM-V** for vision/image analysis
- **Vosk** for offline speech-to-text (optional)
- **RAG fallback** with relevance threshold to avoid hallucinations
- **Semantic topic switch detection** for better multi-turn context handling
- Real-time KiCad netlist validation runs every **30 seconds**
