# Synthetic Data Generator
<img src="app.png">
<p>Hello, welcome to my synthetic data generator. With this tool, you can generate synthetic datasets for you business needs, get a table, and also a CSV file you can download.</p>
<p>This runs on three models for now:</p>
<ol>
<li>OpenAI (gpt)</li>
<li>Anthropic (claude)</li>
<li>Open Source (Ollama qwen3:8b)</li>
</ol>

# Running the Synthetic Data Generator locally

The app is in `main.ipynb`. It opens a Gradio page where you describe the data you want, pick a model, and download the result as CSV or Excel.

## You need

- Python 3 (developed on 3.14)
- An OpenAI API key and an Anthropic API key (both are required, even if you only use one model)
- [Ollama](https://ollama.com), only if you want to use the `ollama` option
- VS Code with the Python and Jupyter extensions, or JupyterLab

## 1. Create a virtual environment

Open a terminal in the folder that contains `main.ipynb`.

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

If you already have a `.venv` that was moved or copied from another folder, add `--clear` to the `venv` command to rebuild it. This removes the packages installed in it.

## 2. Install the packages

```bash
python -m pip install gradio pandas openpyxl python-dotenv openai anthropic ipykernel
```

## 3. Add your API keys

Create a file named `.env` in the same folder:

```
OPENAI_API_KEY=your-openai-key
ANTHROPIC_API_KEY=your-anthropic-key
```

The code expects the OpenAI key to contain `sk-proj-` and the Anthropic key to contain `sk-ant-`. Never commit this file.

## 4. Set up Ollama (optional)

```bash
ollama pull qwen3:8b
```

Keep Ollama running while you use the app.

## 5. Run the app

**VS Code:** open `main.ipynb`, select the `.venv` kernel at the top right, then click **Run All**.

**JupyterLab:**

```bash
python -m pip install jupyterlab
jupyter lab main.ipynb
```

Then choose **Run > Run All Cells**.

The app should open in your browser. If it doesn't, open the local URL printed under the last cell (usually http://127.0.0.1:7860).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Red underlines on imports | Run **Python: Select Interpreter** and choose the one in `.venv` |
| `ModuleNotFoundError` | Check the notebook kernel is `.venv`, then repeat step 2 |
| `TypeError` or `ValueError` about an API key | Check `.env` has both keys, then restart the kernel |
| Connection error with `ollama` | Start Ollama and check that `qwen3:8b` is pulled |
| "Could not process model output" | The model didn't return valid JSON. Try again or ask for fewer rows |