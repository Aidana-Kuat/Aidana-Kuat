# Aidana Kuat

I'm a computer science student at Allegheny College. I build software tools and research how AI systems make decisions together.

## Selected projects

### [Trace](https://github.com/pathakanshu/trace)

**1st place, Agentic AI track at JacHacks 2026**

Trace is a disaster-response app that keeps reports from different sources connected so users can see where information came from. I built the Media tab and evidence checks for uploaded images.

[My code: Media tab](https://github.com/pathakanshu/trace/blob/main/features/media/MediaTab.jac) · [My code: Evidence checks](https://github.com/pathakanshu/trace/blob/main/walkers/evidence.jac)

### [Life Affordability Calculator](https://github.com/Aidana-Kuat/Affordability-calculator)

I built an interactive budgeting tool with Quarto and JavaScript. It estimates how much of a salary is left each month after rent, student loan payments, and other expenses across four U.S. cities.

[Try the calculator](https://aidana-kuat.github.io/Affordability-calculator/)

### [PseudoTest AI](https://github.com/IsseiHasegawa/PseudoTest-AI)

A SteelHacks team project that uses mutation testing to find weak Python tests and NVIDIA Nemotron to propose stronger ones. I added the `uv` project setup so contributors can install and run the CLI in a consistent environment.

[My contribution: uv project setup](https://github.com/IsseiHasegawa/PseudoTest-AI/pull/1)

### [thetool](https://github.com/Aidana-Kuat/thetool)

I built a Python command-line tool that runs a script against multiple inputs and reports which runs pass, fail, or time out.

### [InternMatch](projects/internmatch.md)

I built a local MCP server that compares internship requirements with a sample profile, remembers preferences between sessions, and tracks application status.

### [CodeCrew](projects/codecrew.md)

My CMPSC 303 team built a multi-agent Python test-writing assistant. I implemented the tools it used to inspect source files, run tests, and save generated tests with guardrails.

### [TestBudget AI](https://github.com/IsseiHasegawa/TestBudget-AI)

A team tool that prioritizes tests under a CI time budget. I authored the demo pull request that shows how a coupon change can also break a checkout test in a different file. [My demo PR](https://github.com/IsseiHasegawa/TestBudget-AI/pull/1)

## Research

### Beyond Majority Vote: When Should AI Systems Trust Each Other?

**Independent study · Allegheny College**

I study when large language models make the same mistakes and how that affects the reliability of combining their answers. When several models agree, I want to know how much extra confidence that agreement should give us.

I use MMLU-Pro questions to measure how often models get the same questions wrong. I compare majority voting with methods that combine the models’ probability estimates, and I evaluate both accuracy and calibration.

[Research repository (private)](https://github.com/BeyondVote/mechanism)

## Open source

### [GatorGrade and GatorGrader](https://github.com/GatorEducator/gatorgrade)

I contributed to two open-source tools for automated assignment grading. I reported bugs, proposed testing improvements, participated in issue discussions, and reviewed pull requests.

- **Issue reports:** Reported intermittent command-check failures and a CLI output-format bug across repeated runs. [GatorGrade #263](https://github.com/GatorEducator/gatorgrade/issues/263) · [GatorGrader #368](https://github.com/GatorEducator/gatorgrader/issues/368)
- **Testing and review:** Proposed broader end-to-end grading coverage and reviewed changes for shell timeouts and report history. [Testing proposal](https://github.com/GatorEducator/gatorgrade/issues/319) · [Shell runner review](https://github.com/GatorEducator/gatorgrade/pull/265#pullrequestreview-5685331541) · [Report history review](https://github.com/GatorEducator/gatorgrade/pull/312#pullrequestreview-6283373967)
- **Code contribution:** Submitted a fix that gives invalid YAML `setup` values a clear CLI error and added regression tests. [PR #301](https://github.com/GatorEducator/gatorgrade/pull/301)
- **Report privacy and auto-hint credentials:** Worked on upstream issue #224 and implemented a shared sanitizer in our fork to redact credentials from saved reports and history. The regression tests check that the API key value is redacted while the environment variable name passed to `--auto-hint-key-env` is preserved. I also wrote a guide for configuring auto-hint API keys with environment variables. [Upstream issue #224](https://github.com/GatorEducator/gatorgrade/issues/224) · [Sanitizer PR](https://github.com/Aidana-Kuat/Issue-224/pull/5) · [API key guide](https://github.com/Aidana-Kuat/Issue-224/pull/3)

## Technical writing

- [Introduction to Software Testing](https://github.com/Aidana-Kuat/cmpsc-article-2/blob/main/fb1-fall2026/aidana.qmd) — my section on function inputs, system inputs, and defensive input handling.
- [Developer Development team article](https://github.com/TeamDevDev/www.developerdevelopment.com/pull/81) — the merged article contribution.
