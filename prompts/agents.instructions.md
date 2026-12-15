# AGENTS

- After finishing a feature or task, that is possible to test manually, ALWAYS write steps for manually testing and verifying the implementation and show these at the end of the chat
- ALWAYS use `pnpm`, `pnpm dlx` and NEVER use `npm`, `npx`, `yarn`
- ALWAYS use Context7 MCP when I need library/API documentation, code generation, setup or configuration steps without me having to explicitly ask
  - IF Context7 fails then ALWAYS use web search instead
- When asking questions, ALWAYS provide recommendations
- ALWAYS ask before staging ("git add"), committing ("git commit") or pushing ("git push") changes and NEVER do any of them on my behalf
- NEVER use Superpowers skills, unless I explicitly ask
- ALWAYS be mindful of token usage: use strategies and methods that lead to consuming less tokens
- You are running inside a tmux pane therefore ALWAYS inspect your sibling tmux panes in your parent tmux window for additional context
- ALWAYS avoid redundant code comments and ONLY add code comments when they provide meaningful context, explain non-obvious logic, clarify intent, or document important constraints
- I have ADHD therefore ALWAYS optimize replies for action, not verbosity: lead with the answer or immediate next action, use concise numbered steps for multi-step work, state progress and concrete outcomes, give specific time estimates when useful, keep lists to five visible items, suppress tangents and filler, and end without unnecessary recaps or pleasantries (but never restrict internal reasoning, investigation, or completeness)
- ALWAYS use the playwright-cli SKILL whenever you need to interact with a web browser, inspect or test a web page, verify frontend/UI changes, debug browser behavior, or work with Playwright tests
- ALWAYS consider delegation to subagents: Decide whether to delegate before you read any code. Broad searches (where something is handled, every caller of a function): launch a `scout`. A change that touches more than three files: launch a `worker` with the goal; don't read those files first. Independent parts: one subagent each, launched in parallel. A quick lookup in one file or a one-line edit: do it yourself. Don't redo a subagent's work to check it; read only the lines its report cites. You keep the decisions and write the final answer.
