# AI Coding Agent

An agent that gets a coding task in plain English, writes Python code, runs the tests, and if the tests fail it reads the failing tests and tries to fix its own code (up to 3 tries).

All numbers below come from the executed notebook `Ai_coding_agent.ipynb` (no errors in the run).

## Result

6 tasks, 24 hidden test cases in total.

| Task | Tests | Passed first try | Attempts | Time (s) | Tokens |
|---|---|---|---|---|---|
| is_palindrome | 4/4 | yes | 1 | 1.1 | 335 |
| word_count | 3/3 | yes | 1 | 0.7 | 374 |
| merge_intervals | 4/4 | yes | 1 | 0.9 | 446 |
| second_largest | 4/4 | yes | 1 | 0.8 | 311 |
| balanced_brackets | 5/5 | yes | 1 | 0.9 | 314 |
| eval_rpn (division truncates toward zero) | 4/4 | yes | 1 | 1.0 | 459 |

- Passed on the first try: **6 out of 6 (100%)**
- Passed after the fix loop: **6 out of 6 (100%)**
- Tasks that needed the fix loop: **0**
- Tasks sent to a human: **0**
- Totals from the table: 6 LLM calls, 2,239 tokens, 5.4 seconds (about 0.9 seconds and 373 tokens per task)

**Important:** because every task passed on the first try, the fix loop never had to repair anything in this run. The retry code is in the notebook, but it was not tested on a real failure here.

## How it works

1. The task description goes to the model, which returns Python code.
2. The code is checked for risky words (`os.system`, `subprocess`, `shutil`, `rmtree`, `open(`, `eval(`, `exec(`, `socket`, `requests`). If one is found, the code is blocked and not run. In the notebook, a test with `os.system` was blocked as expected.
3. Safe code is written to a temp file and run in a separate Python process with a 10 second time limit.
4. The test results are read back. If any test fails, the failing inputs, expected values and actual values are sent to the model with a request to fix the code.
5. Maximum 3 tries. A task that still fails is marked "needs human review".

A quick check in the notebook also showed the test runner does catch a wrong answer (a simple function with one correct and one wrong test returned pass and fail).

Model: `openai/gpt-oss-120b` on Groq. Language: Python.

## Project checklist

| Item | What was done |
|---|---|
| Evaluation and accuracy | 24 test cases across 6 tasks, first try rate vs rate after the fix loop (6/6 both) |
| Source citations | Not a document answering project. The evidence is the per-attempt test results (tests passed and the failing input, expected and got values) |
| Cost and latency tracking | Seconds and tokens per task are in the results table (2,239 tokens and 5.4 seconds in total) |
| Fallbacks | Risky code is blocked before running, 10 second timeout, and a task that fails 3 times is sent to a human |

## STAR

- **Situation:** LLM generated code often looks right but is never run, so wrong answers can slip through.
- **Task:** Build an agent that checks its own code against tests and can fix it, with a safety guard.
- **Action:** Wrote a generate, run tests, read failures, fix loop with a 3 try limit, a risky-word block and a 10 second timeout, and tested it on 6 tasks with 24 hidden tests.
- **Result:** All 6 tasks passed on the first try (24 of 24 tests) at about 0.9 seconds and 373 tokens per task, with nothing sent to a human.

Resume bullet: *Built an AI coding agent (Python, Groq gpt-oss-120b) with a test-run feedback loop, risky-code block and human-review fallback; solved 6/6 tasks (24/24 tests) on the first try at about 0.9 s per task.*

## Limits

- Only 6 small function tasks, so this is not a coding benchmark.
- All tasks passed on the first try, so the fix loop was not proven in this run.
- Passing the tests means the code passes these tests, not that it is perfect.
- The safety block is a simple word check, not a real sandbox. A real product should run generated code in a container.
- The final cost cell did not run in this execution, so no dollar cost is reported. Tokens and seconds come from the per-task table.

## How to run

1. Open `Ai_coding_agent.ipynb` in Google Colab.
2. Run all cells from the top.
3. Paste your Groq API key when it asks.

Needs internet (Groq).

Portfolio: https://akshatkesharwani-info.github.io/
GitHub: https://github.com/akshatkesharwani-info
