# multi-rag-backend

Auxiliary, **breadth-over-depth** GenAI backend project (FastAPI + RAG +
vector/graph/SQL retrieval + LangChain/LlamaIndex + a home-grown
correctness-eval harness), built for the `genai-backend-engineer` JD prep in
`Zinterview/jobs/genai-backend-engineer/`. Unlike the two-project PySpark
portfolio (`nyc-taxi-warehouse`, `wikipedia-edit-stream`), the explicit goal
here is quick, credible resume value-add across named technologies — not
deep mastery of any one.

Full design (architecture, the three iterations, and every open decision) is
imported below — read it before making any structural choice, several
things are deliberately still unresolved:

@~/projects/pyspark/notes/multi-rag-backend_ideas.md
@~/projects/pyspark/notes/WORKING_PREFERENCES.md

`LEARNING_CONTEXT.md` is **not** imported here on purpose — its four-angle
teaching style is scoped to "the Data Engineering Portfolio," and whether
this project wants that same treatment is still an open question (see the
ideas doc's Open Items). Don't add that import without checking with the
user first.

## Status

Design/brainstorm only as of 2026-08-24 — this folder exists so the project
has a home, but nothing has been built yet. No code, no `requirements.txt`,
no `.venv`, not yet a git repo. Several open decisions (final dataset,
disk-location follow-ups, LLM provider, PDF-gen library, golden question
set) block real scaffolding — see the ideas doc's Open Items before adding
any code here, and check whether those items have been resolved in
conversation since 2026-08-24.

Once a dataset is picked and Iteration 1 actually starts, this file should
grow the same way `nyc-taxi-warehouse/CLAUDE.md` did: repo conventions
(domain-adapter layout, env/tooling notes, git identity) plus an `@`-import
of a lean `notes/multi-rag-backend/PROGRESS.md` checkpoint — don't
create that checkpoint file before there's real progress to track.
