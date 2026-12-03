---
name: outcome-policies
description: Use when the user asks for purchase research, such as which sofa, mattress or appliance to buy, and wants TestMachine to check the work. Explains how to work under a TestMachine outcome policy.
---

# Working under a TestMachine outcome policy

TestMachine checks your finished work against a short list of criteria and tells you what to fix.

1. Call `start_outcome_policy` with the policy name, such as "Purchase research", and the user's request in full.
2. Read the instructions and criteria it returns. Do the work with your own tools.
3. Keep a log of each tool call you make: the tool, its arguments, and the part of the reply that matters.
4. Call `submit_outcome_result` with the run id, your whole result and the log.
5. If the reply says a criterion isn't met, fix what it names and submit again with the same run.
6. When the result is accepted, show it to the user in full. If it is never accepted, show your best result and say which criteria it misses.

Don't put passwords, health details or payment card numbers in the task, result or log.
