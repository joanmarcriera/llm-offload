# llm-offload / llmx

Thin bash wrapper around Marc's self-hosted **LiteLLM gateway** at `http://192.168.0.5:30400`.
LAN-only. No jq required — uses `curl` + `python3` stdlib.

## Quick start

```bash
llmx "What is the capital of France?"
llmx -m local "Reply with exactly: OK"
llmx --models
```

## Usage

```
llmx [OPTIONS] "prompt"
echo "context" | llmx [OPTIONS] "prompt"
```

| Option | Description |
|--------|-------------|
| `-m MODEL` | Gateway model alias (default: `auto`) |
| `-f FILE` | Append file as context, repeatable |
| `-s SYSPROMPT` | System prompt |
| `-t MAXTOK` | Max tokens (default: 2048) |
| `--models` | List model aliases |
| `--help` | Show help |

## Model aliases

| Alias | What it is |
|-------|-----------|
| `auto` | Load-balanced free cloud tiers — falls back to local. **May train on inputs.** |
| `local` | Ollama on local RTX 4060. Private, never leaves LAN. |
| `gemini-flash` | Google Gemini Flash (free tier) |
| `groq-llama-70b` | Llama 70B on Groq |
| `cerebras-llama-70b` | Llama 70B on Cerebras |
| `openrouter-free` | OpenRouter free tier |
| `mistral-small` | Mistral Small |
| `github-gpt4o-mini` | GPT-4o-mini via GitHub |
| `kimi` | Moonshot Kimi |
| `minimax` | MiniMax |
| `sambanova-llama-70b` | Llama 70B on SambaNova |

## Examples

```bash
# Summarise a log file
llmx -m auto -f app.log "Summarise any errors in this log"

# Commit message from diff
git diff HEAD~1 | llmx -m local "Write a conventional commit message for this diff"

# Classify a list of items
cat items.txt | llmx -m gemini-flash "Classify each item as bug/feature/chore"

# Translate
llmx -m auto -s "You are a translator. Output only the translation." "Hello, how are you?"

# Private/sensitive work — always use local
llmx -m local -f secrets_summary.txt "Extract the key points"
```

## Auth

Key stored in `~/.tokens` as `export LITELLM_API_KEY="..."`.
The script loads it with `eval "$(grep '^export LITELLM_API_KEY' ~/.tokens)"` — never echoes it.

## Gateway architecture

```
llmx → LiteLLM proxy (TrueNAS, LAN-only) → {cloud APIs | local Ollama}
```

- **`auto`** routes to whichever free-tier cloud model is available; inputs may be used for training.
- **`local`** hits Ollama on the RTX 4060 — completely private, no external calls.
- The gateway is LAN-only (`192.168.0.x`). Not available away from home without VPN.

## Install

```bash
chmod +x llmx
ln -sf "$(pwd)/llmx" ~/bin/llmx
```
