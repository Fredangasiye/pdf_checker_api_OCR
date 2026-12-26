# PDF checker (OCR)

This file is read at the start of every Claude Code session. Keep it short.

## Token efficiency rules

Goal: minimise unnecessary token use, API cost and context without compromising code quality.

**Before every action, ask: is this necessary to complete the user's request? If not, don't do it.**

1. **Model selection:** Haiku for simple tasks and quick questions. Sonnet for everyday coding, debugging and implementation. Opus only for complex reasoning, architecture and difficult problems.
2. **Context:** Don't scan the entire project unnecessarily; inspect only files relevant to the current task. Don't read generated folders (`node_modules`, `dist`, `build`). Don't reread files already understood. Use `/compact` when a conversation gets lengthy. Start a new conversation for an unrelated task.
3. **Coding:** Identify the relevant files before changing anything. Make targeted changes, not whole-file rewrites. Preserve existing functionality and architecture. Don't modify unrelated components. Avoid unnecessary refactoring or feature additions. Reuse existing components, functions and styles.
4. **Testing:** Run only tests relevant to the change. Don't run the full suite repeatedly, or rerun passing tests unless something changed. Report errors concisely.
5. **Communication:** Keep responses short and factual. No lengthy explanations of straightforward changes. Don't repeat what is established. Summarise what changed, which files were modified and any outstanding issues. Ask questions only when clarification is genuinely necessary.
6. **Documentation:** Keep the project guide below up to date. Update it when a significant architectural change occurs.
7. **Task management:** Break large tasks into small independent stages: understand the requirement, identify relevant files, implement, run targeted tests, report completion. Skip unnecessary planning or investigation for straightforward tasks.

Prioritise efficient execution, minimal context, targeted code changes and reliable results.

## Project guide

**Overview:** A small Streamlit app that reads a print-artwork PDF and picks out job details such as the material. It reads the PDF's text first and falls back to OCR.space for scans.

**Stack:** Python, Streamlit, pdfplumber, requests. Made for Streamlit Community Cloud or a dev container.

**Key files**
- `pdf_checker_app.py`: the whole app. `MATERIAL_KEYWORDS` at the top lists the materials.
- `config.toml`: Streamlit server settings. `.devcontainer/`: dev container.

**Conventions:** The material list is shared by copy with the repo `pdf_checker_api`. Change every copy that is in use.

**Run:** `pip install -r requirements.txt`, `streamlit run pdf_checker_app.py` (port 8501). No tests; check with one PDF.

**Limitations:** OCR.space is used with its free test key, which has low limits. Uploaded PDFs go to OCR.space when the text can't be read directly, so don't use it for confidential artwork.
