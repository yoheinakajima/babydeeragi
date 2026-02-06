# BabyDeerAGI 👶🦌🤖

Do, a deer, a female deer 🎶

BabyDeerAGI is the newest **Baby<animal>AGI** mod — a continuation of the OG BabyAGI lineage.

It’s roughly **~350 lines** and focuses on making the classic loop **faster + more usable**, without needing GPT-4.

Repo: [https://github.com/yoheinakajima/babydeeragi/](https://github.com/yoheinakajima/babydeeragi/)

OG codebase: [https://github.com/yoheinakajima/babyagi_og](https://github.com/yoheinakajima/babyagi_og)

---

## Quick lineage

These mods build on each other:

* **OG BabyAGI (babyagi_og)** → the original minimal task loop
* **BabyBeeAGI** → task manager + tools + dependencies
* **BabyCatAGI** → one-time task planning + multiple deps + mini-agent tool
* **BabyDeerAGI** → parallel tasks + user input tool + better web-search flow + saving outputs

---

## What’s new in BabyDeerAGI

### 🤹🏻‍♂️ Parallel tasks (faster)

BabyDeerAGI runs tasks in parallel using a `ThreadPoolExecutor`.

* Tasks can run at the same time when their dependencies are satisfied
* `task_ready_to_run()` checks that all `dependent_task_ids` are complete before a task starts

This speeds up workflows a lot, especially when web-search + scraping is involved.

### 👍 3.5-turbo only (no GPT-4 required)

This version is designed to work with **gpt-3.5-turbo**, so you don’t need GPT-4 to experiment.

### 💬 User input tool

There’s an optional `user-input` tool you can toggle on:

* When enabled, the agent can ask you a question mid-run
* Meanwhile, other tasks can continue running (because parallelism)

Toggle:

* `user_input=False` → off
* `user_input=True` → on

### ✍️ Query rewrite in the web-search tool

Web-search is upgraded: instead of assuming the task text is the perfect query, BabyDeerAGI:

1. Takes the task (and optionally dependent task output)
2. Uses `text_completion_tool()` to rewrite it into a better **Google search query**
3. Searches via SerpAPI
4. Scrapes results
5. Rewrites the extracted info into a single report **without dropping facts**

### 📥 Saves results

At the end, it writes a timestamped output file:

* `output/output_<timestamp>.txt`

So you get a clean run artifact without copy/pasting the terminal.

---

## Tools

Tool availability is dynamic:

* **`text-completion`** (always)
* **`web-search`** (only if `SERPAPI_API_KEY` is set)
* **`user-input`** (only if `user_input=True`)

---

## Quick start

1. Set your keys:

* `OPENAI_API_KEY`
* `SERPAPI_API_KEY` *(optional — enables web-search)*

2. Set your objective:

* `OBJECTIVE = "..."`

3. (Optional) enable user input:

* `user_input=True`

4. Run the script.

You’ll see:

* An initial task list
* Tasks moving through: `incomplete` → `running` → `complete`
* Outputs streaming into a running `session_summary`
* A saved output file at the end

---

## Examples

Some examples of BabyDeerAGI in action:

* [https://x.com/yoheinakajima/status/1662874358447230976](https://x.com/yoheinakajima/status/1662874358447230976)

---

## The vibe

BabyDeerAGI is basically:

> “Take the BabyCat structure, add parallel execution, add optional human-in-the-loop input, and make web-search smarter + more report-like.”

🦌
