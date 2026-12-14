---
title: Lezzet Kafe Tool-Calling Asistan
emoji: 🍽️
colorFrom: red
colorTo: yellow
sdk: gradio
sdk_version: 5.49.1
app_file: app.py
pinned: false
---

# 🍽️ Lezzet Kafe: a tool-calling ordering agent

A Turkish-speaking restaurant assistant that takes orders in natural language and acts on a real
SQLite database through function calls. It answers menu questions, places orders (with stock
checks and price calculation) and reports order status. The model never invents data: every
answer comes from what the tools return.

**🔗 Live demo:** https://huggingface.co/spaces/senemde/tool-call-restaurant

![Demo: chat on the left, live tool-call log on the right](demo.png)

---

## What it does

```
👤 Merhaba, tatli menusunde neler var?
    🔧 get_menu({"category": "tatli"})
    📦 {"count": 3, "items": [{"name": "Baklava", "price": 140.0, ...}, ...]}
🤖 Menude sunlar var: Baklava (140.0 TL), Kunefe (120.0 TL), Sutlac (90.0 TL).

👤 2 adet kunefe siparis etmek istiyorum.
    🔧 create_order({"customer": "Musteri", "items": [{"name": "Kunefe", "quantity": 2}]})
    📦 {"order_id": 2, "status": "hazirlaniyor", "total": 240.0, ...}
🤖 Siparis #2 olusturuldu. Toplam: 240.0 TL.

👤 Bir tane uzay burgeri alabilir miyim?
    🔧 create_order({"customer": "Musteri", "items": [{"name": "Uzay Burgeri", "quantity": 1}]})
    📦 {"error": "'Uzay Burgeri' menude yok. Once get_menu ile kontrol edin."}
🤖 Uzgunum, 'Uzay Burgeri' menude yok. Once get_menu ile kontrol edin.
```

This is real output from `scripts/demo_cli.py` with the offline mock backend. With the real
model the replies are more natural, but the tool calls and results are the same.

The right-hand panel of the demo shows every tool call and its raw result, so you can check
that each answer is backed by real data.

## How it works

```
user message
     │
     ▼
agent.chat ──► llm.generate ──► model returns tool_calls
     ▲                                 │
     │                   TOOL_REGISTRY runs the real function
     │                                 │
     │                     reads from / writes to SQLite
     │                                 │
     └──── result goes back to the model as a "tool" message ──► final answer in Turkish
```

The agent loops until the model answers in plain text, with a cap of 5 tool rounds per turn.

| Tool | Type | What it does |
|------|------|--------------|
| `get_menu(category?)` | read | Lists the menu, optionally filtered by category |
| `create_order(customer, items, table_no?)` | write | Validates items and stock, creates the order, decrements stock, computes the total |
| `check_order_status(order_id)` | read | Returns status, items and total for an order |

**Model:** `Qwen/Qwen2.5-72B-Instruct` through Hugging Face Inference Providers (OpenAI-compatible
`chat.completions` with native `tools`). Any tool-capable model can be swapped in with `MODEL_ID`.

## Design decisions

- **Guardrails live in the data layer, not only in the prompt.** The system prompt tells the
  model not to guess, but the tools enforce it: an unknown product or insufficient stock returns
  `{"error": ...}` and no order is written. Even if the model tries to order something that
  doesn't exist, nothing bad reaches the database.
- **Validate everything, then write.** `create_order` checks every line item before inserting
  anything, so a multi-item order with one bad item leaves no partial order behind.
- **Tool failures don't crash the conversation.** Unknown tool names, bad arguments and
  database errors are caught and sent back to the model as error messages it can explain to
  the user.
- **One output contract for every backend.** `llm.generate` always returns
  `{"content", "tool_calls"}`. That made it possible to add a deterministic **mock backend**
  that runs without an API key, so the agent loop, tools and UI can be tested offline.
- **Fallback parsing.** Some models put tool calls in the text as `<tool_call>{...}</tool_call>`
  instead of the structured field; `llm.py` parses those too.
- **Clear layers.** `database.py` (SQLite only) → `tools.py` (business logic) → `llm.py`
  (model access) → `agent.py` (loop and routing) → `app.py` (UI).

## Project structure

```
tool-call-restaurant/
├── app.py                 # Gradio UI with live tool-call log
├── chat_template.jinja    # ChatML-style Jinja2 template with tool support
├── src/
│   ├── database.py        # SQLite connection, schema, seed data
│   ├── tools.py           # get_menu / create_order / check_order_status + TOOL_REGISTRY
│   ├── tool_schemas.py    # JSON schemas passed to the model
│   ├── llm.py             # HF Inference / mock backends, tool-call parsing
│   └── agent.py           # Conversation loop and tool routing
└── scripts/
    ├── demo_cli.py        # End-to-end demo in the terminal
    └── test_smoke.py      # Tests for tools and guardrails
```

## Run it locally

```bash
pip install "gradio==5.49.1"
pip install -r requirements.txt

# tests: menu read, order + stock decrement, status, unknown product, low stock, missing order
python -m scripts.test_smoke

# end-to-end demo without an API key (mock backend)
LLM_BACKEND=mock python -m scripts.demo_cli

# with the real model
export HF_TOKEN=hf_xxxxx
python -m scripts.demo_cli
python app.py
```

If `HF_TOKEN` is set the app uses the real model, otherwise it falls back to the mock backend.
The UI shows which mode is active.

## Custom chat template

`chat_template.jinja` is a ChatML-style template (`<|im_start|> ... <|im_end|>`) for running
the agent with a local `transformers` model. It injects tool schemas into the system message,
renders assistant tool calls as `<tool_call>{...}</tool_call>` and tool results as
`<tool_response>...</tool_response>`. Use it with `tokenizer.apply_chat_template`.

## Limitations and next steps

- Single SQLite file and in-memory chat state: fine for a demo, not for concurrent users.
- The mock backend is keyword rules, not a language model; it exists for testing only.
- Order status never changes after creation; there is no kitchen-side tool yet.
- **Next:** add speech-to-text and text-to-speech so the same agent can take orders by voice,
  plus tools for cancelling and editing orders.

## License

MIT

