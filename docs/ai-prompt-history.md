# Prompts used

## Recovered prompts

1. "improve the plan, reread the md file closely and figure out all the deliverables and steps that are needed to get full points"
2. "the topic proposal has been approved, it is also in the md file at the end. the content of the proposal can be expanded and adjusted but must include the proposal contents."
3. "ok continue"
4. "you have to separate baseline and hardened versions into two different branches"
5. "show all branches"
6. "what is status branch?"
7. "git push remote -origin"
8. "change to baseline and push it too"
9. "what is is structure of repo"
10. "can you explain the code, i have to present it"
11. "i want to create a new git repo for the course project, with the two branches"
12. "remove the branches, just have two different files, with hardened code and baseline"
13. 
    >Audit the following code for dead, redundant, and bloated logic. Do not rewrite the whole file yet—first give me a structured cleanup plan grouped by risk level.
Check specifically for:
    > 1. Dead code: Unused variables, imports, parameters, helper functions, and unreachable branches.
    > 2. Redundant state & logic: Duplicate checks, variables that can be derived instead of stored, and wrapper functions that add no abstraction value.
    > 3. Over-engineering & bloat: Unnecessary abstractions, verbose boilerplate that can use built-in language features, and overly nested conditionals.
    > 4. Side-effect risks: Flag anything that looks unused but might be invoked dynamically, serialized, or relied on externally
    > For each finding, list:
    > - Exact location (function/line)
    > - Category (Dead / Redundant / Bloated)
    > - Why it is safe (or risky) to remove
    > - Minimal replacement
    > - After the audit table, provide the cleaned code with behavior preserved 100%.
    
14. "implement plan then test it"
15. "can you open browsers and playtest the website, I want to know if the website can perform all the tasks"
16. "our main assignment is to show that we hardened the code, prevent unauthorized access, how do we show that more clearly to the professor"

17.  Read the README and relevant source files. Explain this project in plain language for a course presentation: what the app does, what IDOR means in this context, and what the baseline and hardened versions demonstrate. Do not claim tests or browser checks were run unless you run them and report the commands and results.

18. Inspect the baseline and hardened authorization code and the task routes. Summarize the access rules in a small table for anonymous users, standard users, and admins. Cite the relevant files and explain how unknown roles are handled. Flag anything you cannot verify from the code.

19.  Run the test command documented in the README. Report the exact command, whether it passed, and the test names or summary shown by the runner. If anything fails, include the relevant failure and do not describe the suite as passing.

20.  Using the README instructions, write a short classroom demo script comparing baseline and hardened behavior with only the project's synthetic accounts and tasks. Include the expected observation for a cross-owner request, an owner's own task, and an admin action. Do not invent account credentials or claim I performed the demo.

21. Help me draft an AI-use disclosure from the recovered prompt history and project materials. Keep recovered prompts separate from reconstructed examples. Do not infer which code I personally wrote, reviewed, changed, or tested. Ask me to fill in those details, and note that the earliest session is unavailable.

22.  Check this proposed presentation claim against the implementation: "Unknown roles have no permissions." Locate the supporting code or tests, explain whether the claim is accurate, and suggest a narrower correction if it is not. Do not treat README statements as proof that a test or demo was actually run.
