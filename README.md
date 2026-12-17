# ReEntry — Missed school. Not your future.

ReEntry is a browser-based recovery planner for students returning to school after an interruption. It prioritizes prerequisite lessons, respects realistic study-time limits, tracks progress, and identifies projected deadline conflicts early enough to ask a teacher for support.

## Run
Open `index.html` in a current desktop browser, or serve the four website files from any static host. No installation, API key, account or backend is needed. The first visit loads seven fictional tasks, not real student records. To begin from scratch, use Accessibility → Clear all tasks.

## Features
- Add, edit, delete, search and complete missed work, including multiple prerequisites.
- Create a 7- or 14-day plan with daily time limits and individual overrides; zero minutes is valid.
- Complete the next study block and replan using remaining capacity.
- Detect projected late or unscheduled work and create an editable teacher message; export a text plan.
- Local storage when available; no transmission of student data, larger text, high contrast and responsive layout.

## Algorithm
Each task has an estimated duration, completed minutes, deadline, importance and prerequisite IDs. A depth-first traversal rejects dependency cycles. The planner propagates the earliest effective due date and highest importance backward through unfinished prerequisite chains. For each day it selects the ready task with the earliest effective deadline, then importance and dependent count as tie-breakers. It allocates blocks up to 25 minutes, never exceeding available capacity. A dependent becomes ready only after its prerequisites are complete. Projected late and unscheduled tasks are reported separately. This is a deterministic greedy heuristic, not machine learning or a guarantee of optimality. Students enter their own estimates and prerequisites.

## Files
- `index.html`: page structure and dialogs
- `styles.css`: responsive styling and accessibility modes
- `engine.js`: scheduling and validation logic
- `app.js`: interactive UI, browser storage, export
- `test-engine.js`: automated engine tests (run `node test-engine.js`)

## Testing and limitations
13 automated Node.js tests passed. Chromium UI flows were tested using the actual page, styling and scripts injected into a browser document; the sandbox blocked normal navigation, so storage was simulated for the persistence check. The public deployment, actual browser storage across reloads on the hosted origin, Safari/Firefox and assistive technologies must still be checked by the entrant. No clinical, accessibility-compliance or learning-outcome claims are made. The example is fictional. The algorithm is not proven optimal; it cannot verify time estimates or negotiate extensions. No cloud sync, LMS integration or automatic teacher messaging.

## AI assistance / attribution
ChatGPT (GPT-6.2) generated the project concept, initial implementation, visual design, automated tests, documentation and submission/demo drafts at the entrant's request during Ryze Hacks 2026. The entrant should review, test, customize and be able to explain the code before submitting, and describe their actual contributions accurately. No AI service is used inside the application. The prototype uses HTML, CSS and JavaScript and browser APIs, with no external application dependencies. Screenshots depict fictional example data.
