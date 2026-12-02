# AI agent bootstrap

This repository does not contain organization or project governance knowledge.

Before planning or implementation:
1. Read `.ai/governance.json`.
2. Authenticate to the private central governance repository using your approved developer credentials. Do not add central credentials to this repository or CI.
3. Clone or use `guruparam/org-ai-governance` outside this application worktree and checkout the exact commit in the pointer. Never substitute `main`.
4. From that exact central checkout run:
   `python3 scripts/session.py <this-repo>/.ai/governance.json guruparam/food-order --app-root <this-repo>`
5. Confirm the session reports `head_verified=true`, the expected project/components, and review any version drift.
6. Load the returned `context.instruction_files` in order before planning.
7. Inspect current repository source/manifests and follow the central approval/validation workflow.

Application roots: Next.js frontend at repository root; Python backend under `backend/`.

Do not copy central skills, project instructions, references, assets, or generated session manifests into this repository.
If the pinned private governance context cannot be resolved, stop before implementation.
