# Part 0 — Exercises 0.4, 0.5 and 0.6

Exercises 0.1 (HTML), 0.2 (CSS) and 0.3 (HTML forms) are reading exercises:
the course material itself states that they are *not submitted to GitHub*.

The three requested diagrams are Markdown with Mermaid syntax (GitHub renders
them directly in the file view):

| Exercise | File |
|---|---|
| 0.4 — New note (diagram of the traditional version) | [`exercise-0.4-new-note.md`](./exercise-0.4-new-note.md) |
| 0.5 — Diagram of the single page application (SPA) version | [`exercise-0.5-spa-diagram.md`](./exercise-0.5-spa-diagram.md) |
| 0.6 — New note in the single page application version | [`exercise-0.6-new-note-spa.md`](./exercise-0.6-new-note-spa.md) |

## What distinguishes 0.4, 0.5, and 0.6

In **0.4** (traditional form flow), submitting the form sends an HTTP `POST` (`application/x-www-form-urlencoded`) to `/exampleapp/new_note`. The server responds with **`302 Found`**, forcing the browser to perform a **full page reload** (`GET /exampleapp/notes`, `main.css`, `main.js`, and `data.json`).

In **0.5** (SPA initial load), the server returns an HTML shell (`/exampleapp/spa`) alongside `main.css` and `spa.js`. The **browser** runs `spa.js`, fetches `/exampleapp/data.json`, and renders the notes list into the DOM—after this initial load, the page does not reload on updates.

In **0.6** (SPA new note), `spa.js` intercepts the submit event with `e.preventDefault()`, appends the note locally and redraws the DOM immediately, and sends an asynchronous JSON `POST` (`application/json`) to `/exampleapp/new_note_spa`. The server returns **`201 Created`**—no `302` redirect, no `GET /data.json`, and no page reload.

## Who did what

This work was produced by a human owner working together with an AI engineer
agent.

**Randolf Joan — course owner and supervisor.** Owns the architecture,
supervises and evaluates the design decisions, approves the ones that change
the shape of the solution, manages the agentic loop (what the agent may build
on its own, what needs a decision, what gets checked before it leaves the
machine) and owns the course enrolment and the final submission.

**ATLAS — AI engineer (implementation and verification).** Reads the official
course material and extracts the literal statement of every exercise, so the
diagrams are based on the source text and not on memory; writes the solutions
and the checks that validate them; packages the delivery (repository layout,
documentation) and keeps the documentation honest about what was verified and
what was not; prepares the submission and reports the result with its limits.

The human keeps the final decision on anything that matters and remains
responsible for what is delivered and published.

## How this part is submitted

The course is migrating to a new platform, and the two systems handle the
parts differently. This is a **part 0-5** part, so it goes through the **old**
exercise system:

- **Parts 0-5** (this one): the old system at
  <https://studies.cs.helsinki.fi/stats/courses/fullstackopen>. You upload the
  solution to GitHub and paste the link into that system. The material stays
  on the course website.
- **Parts 6 onwards**: the new platform at <https://courses.mooc.fi>. One
  repository per part, with the required structure and the necessary automated
  tests. Passing the tests is mandatory, and in the last exercise of each part
  you submit the repository URL for review.

So for this part:

1. The code lives in this repository, in the `part0/` directory, following the
   course convention of one directory per part.
2. In the old exercise system, part 0 is marked as completed and the link to
   this repository is pasted.

## A note on the platform's own guidance on AI

The course material has a section titled "Using LLMs". It does not forbid AI
assistants; it asks for them to be used in moderation, so that the learning
stays with the student: try on your own first, pinpoint the exact problem,
and use AI for explanations, debugging, peer review and design support rather
than as a substitute for thinking and practice.

This delivery follows that shape: the diagrams were produced from the literal
exercise statements, each one is checked against what the exercise asks for,
and the human owner reviews the result and decides what is submitted.
