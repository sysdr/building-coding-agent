# Building Autonomous Coding Agents

**An agent that fixes one bug proves nothing. Build one, measure it, and defend the number.**

In 54 lessons you build a program-repair agent and test it on the SWE-bench family of benchmarks. Ten numeric gates run through the course, and you do not move on past a failed one.

[![full course: 54 lessons](https://img.shields.io/badge/full_course-54_lessons-D92B21?style=flat-square)](https://codingagent.substack.com/p/autonomous-program-repair-curriculum?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent) [![Substack: Building Autonomous Coding Agents](https://img.shields.io/badge/Substack-Building_Autonomous_Coding_Agents-FF6719?style=flat-square)](https://codingagent.substack.com/?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent)

### [Start with Lesson 0 →](https://codingagent.substack.com/p/watch-it-work-then-watch-it-fail?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent)

**Who it is for:** Engineers who want to build a coding agent, or judge one before trusting it.

## Start with the first 3 lessons

Free to read on Substack.

| | Lesson | Code |
|---|---|---|
| **Lesson 0** | [Watch It Work. Then Watch It Fail.](https://codingagent.substack.com/p/watch-it-work-then-watch-it-fail?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent) | [`lesson-00-watch-it-fail/`](lesson-00-watch-it-fail) |
| **Lesson 1** | [LLM Foundations for Agentic Coding](https://codingagent.substack.com/p/lesson-1-llm-foundations-for-agentic?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent) | [`lesson-01-llm-foundations/`](lesson-01-llm-foundations) |
| **Lesson 2** | [The Landscape, Honestly](https://codingagent.substack.com/p/lesson-2-the-landscape-honestly?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent) | [`lesson-02-landscape-and-scaffold/`](lesson-02-landscape-and-scaffold) |

## Run it now

You need: Python 3 and make. The tests run offline; the live demo needs your own model API key.

```bash
git clone https://github.com/sysdr/building-coding-agent.git
cd building-coding-agent/lesson-00-watch-it-fail
make setup
make test
make verify
```

## Get the full course

**After the first 3 lessons:** Baselines, test-leakage firewalls, localization and retrieval, safe editing, sandboxing, orchestration and ablations.

### [Subscribe to Building Autonomous Coding Agents on Substack →](https://codingagent.substack.com/subscribe?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent)

Want the whole plan first? [Read the curriculum](https://codingagent.substack.com/p/autonomous-program-repair-curriculum?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent).

---

By [SystemDR](https://systemdrd.com/?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent): hands-on courses in system design, distributed systems and AI engineering. You build the system, run it and break it. [All courses](https://systemdrd.com/courses/?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent) · [Free lessons](https://systemdrd.com/trial-lessons/?utm_source=github&utm_medium=readme&utm_campaign=building-coding-agent)
