---
name: write-paper
description: Draft a LaTeX research paper from an idea file and an experiment log with the PaperOrchestra pipeline. Use when the user asks to run PaperOrchestra or to generate a paper from raw research materials.
---

# Write a paper with PaperOrchestra

Code lives in `${CLAUDE_PLUGIN_ROOT}`. Write all outputs and environments in the user's project, never inside the plugin directory.

## 1. Check inputs

- Raw materials directory containing `idea_sparse.md` and `experimental_log.md` (other names: `--idea_filename`, `--experimental_log_filename`).
- Without plotting, figures go in `<raw_materials>/figures/`.
- Template: `${CLAUDE_PLUGIN_ROOT}/templates/cvpr2025` or `.../iclr2025`, or the user's own.

Ask for anything missing. Do not invent experimental results.

## 2. Check environment

- Python 3.11, and `pdflatex` plus `bibtex` on PATH.
- Install dependencies:

```bash
python3.11 -m venv .venv-paper-orchestra
.venv-paper-orchestra/bin/pip install -r "${CLAUDE_PLUGIN_ROOT}/requirements.txt"
```

- Environment variables: `GEMINI_API_KEY` (or `VERTEX_AI_PROJECT` and `VERTEX_AI_LOCATION`) for the default Gemini models; `OPENAI_API_KEY` for OpenAI models; `SEMANTIC_SCHOLAR_API_KEY` is optional. Check only whether they are set; never print their values.

## 3. Confirm before running

Tell the user, and wait for a yes:

- The run calls paid model APIs.
- `--use_plotting true` executes model-generated Python on this machine with no sandbox.
- The pipeline prints the Semantic Scholar key to its output, so logs must be treated as secret.
- An existing `<output_dir>/raw_materials` is deleted and replaced.

## 4. Run

Use a new output directory. The run is long, so run it in the background and follow the log.

```bash
.venv-paper-orchestra/bin/python "${CLAUDE_PLUGIN_ROOT}/paper_writing_cli.py" \
  --raw_materials_dir <raw_materials> \
  --latex_template_dir <template_dir> \
  --output_dir <new_output_dir> \
  --use_plotting false
```

Model options: `--writer_model_name`, `--reflection_model_name`, `--research_cutoff YYYY-MM`.

## 5. Report

Give the path of the generated PDF and LaTeX, plus any compile errors. Remind the user to verify every citation, number and claim before submitting anywhere.
