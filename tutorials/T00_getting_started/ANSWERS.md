# T00 · Answers

**Name: Xu Nuo**
**Student ID: QIU-202410-007801**
**Course code: BCS2044**

## Question 1 · Environment check

```text
Python 3.14.10  (C:\Users\G16\OneDrive\桌面\BCS2044-QIU-202410-007\.venv\Scripts\python.exe)
  numpy       2.5.5
  pandas      3.1.2
  matplotlib  3.11.2
  seaborn     0.13.2
  sklearn     1.9.1
  dotenv      installed

  AI laboratory environment is ready.
```

## Question 2 · Check results

```text
PASS  percept=('A', 'Dirty')  expected='Suck'  got='Suck'
PASS  percept=('A', 'Clean')  expected='Right'  got='Right'
PASS  percept=('B', 'Dirty')  expected='Suck'  got='Suck'
PASS  percept=('B', 'Clean')  expected='Left'  got='Left'

4 of 4 checks passed.
```

## Question 3 · Explain it

1. Why is this a simple reflex agent and not a model-based agent?

   It only uses the current percept to choose an action. It does not remember past information.

2. A situation where the agent behaves badly, and the extra information that would fix it:

   The agent may keep moving between A and B when both are clean. It needs to remember the status of both rooms to know when to stop.

---

## AI use declaration

Tick one and describe briefly. Be honest: using AI is allowed, hiding it is not.

- [ ] I did not use any AI tool for this tutorial.
- [x] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
| Q1 | ChatGPT | Help with Python setup. | I ran the environment check. |
| Q2 | ChatGPT | Help with writing the agent code and fixing indentation. | I ran the test and confirmed all four checks passed. |
| Q3 | ChatGPT | Help understanding the questions and writing answers. | I read and checked the answers. |