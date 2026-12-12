# CodeCrew

CodeCrew was a final team project for CMPSC 303 at Allegheny College. We built a Python assistant that uses multiple agents to inspect a project, write tests, and run them.

## My contribution

I owned the tools layer. I implemented the tools that list and read project files, inspect source code, run tests, save generated test files, and reset a work session. I also wrote tests for the tools.

The assistant needed a controlled way to interact with a real project. My tools checked that paths stayed inside the project, validated generated Python before saving, and protected existing files from accidental overwrites. Changes that required approval went through a human confirmation step.

## Example workflow

1. Inspect the project and select a Python file.
2. Draft tests for a behavior in that file.
3. Ask for approval before saving a generated test file.
4. Run the test suite and inspect the output.

## Team

Ritesh prepared the sample project, and Anupraj worked on the agent configuration. The team’s implementation lives in our course repository.
