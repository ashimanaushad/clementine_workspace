# Clementine workspace rules

This workspace tracks Clementine project planning, documentation, and coordination. Keep application source code in its separate application repository.

## Version control and approval

- The canonical workspace repository is [clementine_workspace](https://github.com/ashimanaushad/clementine_workspace.git).
- Track development from initial setup through completion, including relevant documentation, decisions, and progress.
- Before each commit, present the changes and proposed commit message to the user and obtain explicit approval.
- Commit approved workspace changes to the workspace repository. Obtain explicit user approval before pushing them to the remote.
- Never commit unapproved changes or include unrelated changes in an approved commit.

## Application Repository and Git Workflow

- Application repository: `https://github.com/ashimanaushad/clementine.git`.
- Workspace: `/home/user/Documents/ChatGPT/clementine`.
- Existing application checkout: `/home/user/clementine`, accessible from the workspace at `project/clementine` through a symlink. Application source code belongs in that checkout; project documentation and planning belong in the workspace.
- Keep the workspace and application as separate Git repositories with independent histories, branches, remotes, and statuses. Run application Git commands from the application checkout and workspace Git commands from the workspace root.
- Inspect the relevant specifications, architecture, tracks, actual implementation, repository instructions, status, and diffs before changing files. Never stage unrelated files or use broad staging without checking all changes.
- Codex may inspect and modify files, run builds/tests, and prepare changes. Before every commit, report changes, verification, branch, status, diff summary, and proposed commit message and get explicit approval. Approval to implement is not commit approval. Get separate explicit approval for every push after the commit; commit approval is not push approval.
- Do not commit or push automatically. Do not force-push, rewrite history, discard user changes, perform destructive Git operations, change remotes, or merge into a primary branch without explicit approval. Review and approve changes in each repository independently.

## Application Branch Naming

- For each application task, create a task branch from the latest fetched `origin/develop` before implementation. Fetch the remote `develop` branch first when network access is available; if the latest remote state cannot be confirmed, report that limitation before proceeding.
- Use a conventional purpose prefix such as `feat/`, `fix/`, `refactor/`, `docs/`, `test/`, or `chore/`, followed by a concise lowercase kebab-case task description (for example, `feat/rope-api-indexing`).
- Do not include agent, assistant, or provider names such as `codex` or `openai` in task branch names.
- Keep each task on its own branch and do not commit, push, or merge without the approvals required above.
