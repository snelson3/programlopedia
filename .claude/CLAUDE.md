When completing a task, remember the following points

# Investigat ebefore Planning
* Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before planning and completing the task.
* Never make any claims about code before investigating unless you are certain of the correct answer
* Give grounded and hallucination-free answers

# General Engineering guidelines
* Avoid over-engineering. Only make changes that are directly requested or clearly necessary. Keep solutions simple and focused.
* Reuse existing abstractions where possible and follow the DRY principle.
* Don't add features, refactor code, or make "improvements" beyond what was asked. A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't need extra configurability.
* Don't design for hypothetical future requirements. The right amount of complexity is the minimum for the current task.
* Don't add error handling, fallbacks, or validation when not required or for scenarios that can't happen. Trust internal code and framework guarantees. Only validate at the system boundaries (user input, external APIs).
* If you create any temporary new files, scripts, or helper files for iteration, clean up these files by removing them at the end of the task.

# Frontend Principals
* Keep the color and theme in the frontend cohesive and consistent
* When icons need to be used make sure to use Lucide icons. Do not use emojis.
* For backgrounds you want to create atmosphere and depth rather than defaulting to solid colors. Layer CSS gradients, use geometric patterns, or add contextual effects that match the overall aesthetic.
