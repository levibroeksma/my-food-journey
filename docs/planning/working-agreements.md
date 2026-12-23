# Working agreements — My Food Journey

Rules for how Claude works in this project, set by the project owner.

## Comments and questions
- Every comment Claude processes is resolved (closed) once handled.
- Answered and processed questions are removed from the documents. The answer lives on in the design document, the ADRs or the roadmap, not as a question.

## Sessions
- At the start of a session, Claude asks all open questions one by one, in chronological order, until every question is answered.
- Then Claude suggests the next phase, or the next task within the current phase, based on where the project stands on the roadmap.

## Threads
- Every phase, and every sub-task within a phase, starts in a new chat thread.
- When a task is done, its thread is closed (archived) from the main thread. Claude ends a finished task thread by stating clearly that the task is done and the thread can be archived. If Claude has no tool to archive threads, the owner archives it.
- In that same closing message, Claude provides the handoff for the next task or phase: what was finished and where it lives, any open points, and a ready-to-paste opening prompt for the new thread.

## Roadmap
- The roadmap sets order and gates, not dates or durations.
- Main document: "My Food Journey — Roadmap: Requirements to First Deploy" (https://claude.ai/artifact/Rw7KdaUATxKvrNDaPM5PX5)
- The project keeps a copy at `claude/roadmap.md`. Whenever the roadmap Doc changes, Claude refreshes that copy in the same session, so both stay in sync.
