# open-pygent

A small Python coding agent. You give it a prompt; it plans, calls tools, and keeps going until it has a final answer. File access is confined to the `calculator/` directory, which is a sandbox for trying the agent — not the agent itself.

The agent lives in the project root: the chat loop, the tool schemas, and the system prompt. `calculator/` is a tiny expression calculator the agent can list, read, edit, and run while you experiment.

## How it works

`main.py` sends your prompt to [OpenRouter](https://openrouter.ai/) (`openrouter/free`) with four tools. When the model returns tool calls, `call_function.py` runs them and feeds the results back. That loop repeats for up to 20 turns, then prints the model's final message.

Every tool call is forced to use `./calculator` as its working directory. The model never chooses that path. Each tool also rejects paths that resolve outside that directory, so a prompt cannot read or write the agent code, your home directory, or anything else on the machine.

File reads are capped at 10,000 characters (`config.py`). Python scripts the agent runs are killed after 30 seconds.

## Tools

| Tool | What it does |
| --- | --- |
| `get_files_info` | Lists a directory under `calculator/`, with size and whether each entry is a directory |
| `get_file_content` | Reads a file, truncating after 10,000 characters |
| `write_file` | Creates or overwrites a file (and parent directories if needed) |
| `run_python_file` | Runs a `.py` file with optional arguments and returns stdout, stderr, and a non-zero exit code |

## The calculator sandbox

`calculator/` is a small infix calculator (`+`, `-`, `*`, `/`) with operator precedence. The agent is pointed at it so you can ask it to inspect the code, fix a bug, add an operator, or run an expression without touching the agent.

```bash
python calculator/main.py "3 * 4 + 5"
python calculator/tests.py
```

Expressions are space-separated tokens, for example `2 * 3 - 8 / 2 + 5`.

## Setup

Requires Python 3.13. Dependencies are in `pyproject.toml` (`openai`, `python-dotenv`).

```bash
uv sync
```

Create a `.env` file in the project root (it is gitignored):

```
OPENROUTER_API_KEY=your_key_here
```

## Usage

```bash
uv run python main.py "List the files in the calculator and explain how evaluate works"
uv run python main.py --verbose "Run calculator/tests.py and fix any failing tests"
```

`--verbose` prints token usage for each model response. Tool calls are printed on every run. An empty prompt exits with an error. If the model is still calling tools after 20 turns, the process exits with status 1.

## Layout

```
main.py                  Chat loop and CLI
call_function.py         Dispatches tool calls into calculator/
prompts.py               System prompt
config.py                Read-size limit
functions/               Tool implementations and JSON schemas
calculator/              Sandbox app the agent is allowed to touch
test_*.py                Manual checks for each tool
```

The scripts named `test_*.py` in the project root are manual checks for the tools (including paths that should be rejected). They are not the calculator's unit tests; those live in `calculator/tests.py`.
