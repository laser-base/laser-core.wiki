# Problem Statement

We love our LASER AI, JENNER, but as software, we need a way of testing it. And that means not manual testing but automated. In short, assuming we can define a set of prompts that we expect to "work", we want to have a way of automatically sending those prompts to the AI, getting code back, and making sure that code "is good".

## Problem Statement Unpacked
For our set of test prompts, we want to:
- Send them to an AI webservice (enterprise hosted MCP server), and get python code back.
- Run the code in an environment with laser(*) fully installed (docker image).
- Capture the output from running the code.
- Compare the output of the code to an expected result.
- Report pass/fail.

We want these prompts/tests to go from something very simple to become progressively more demanding.

## Prompts

...