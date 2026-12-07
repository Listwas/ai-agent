# AI Agent CLI

A small Python command-line client that sends a single prompt to the Gemini API and prints the response. It can also report the prompt and response token counts.

The script targets `gemini-2.0-flash-001`, which Google retired on June 1, 2026. A successful response requires updating the model in the source. [Gemini API deprecations](https://ai.google.dev/gemini-api/docs/deprecations)

## Features

- Accepts a quoted prompt as the first argument.
- Prints the prompt and token counts when called with `--verbose`.

## Tech stack

Python 3.13 or newer, Google Gen AI SDK, and python-dotenv.

## Run locally

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install google-genai==1.12.1 python-dotenv==1.1.0
```

Set `GEMINI_API_KEY` in your environment or a local `.env` file. Keep the key out of Git. The command format is:

```sh
python main.py "Explain binary search in two sentences." --verbose
```

With an API key configured, running without a prompt prints `no prompt provided. aborting..` and exits with status 1.
