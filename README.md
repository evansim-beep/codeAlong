# CodeAlong

In a live coding lecture, students fall behind quietly, and the prof often can't tell who is stuck. CodeAlong lets the class follow along in the browser and shows the prof who needs help, and why.

- **Live app:** https://code-along-andrics-goons.vercel.app
- **Demo video:** https://www.youtube.com/watch?v=t_L6mUZ0DQM
- **Log in as a prof:** `prof@codealong.test`
- **Log in as a student:** `alex@codealong.test`
- **Password for both:** `pass1234`

To see both sides, log in as the prof in one window and the student in a private window, then join the class with the code `CART42`. Use Chrome or Edge.

## What happens in a class

1. The prof opens a lesson and students join with a code or QR.
2. Students write and run the same project in their browser, with nothing to install.
3. Anyone who is stuck presses **Help**. A TA sees their code and an AI diagnosis.
4. The prof sees what the class is stuck on, grouped and counted.
5. After class, the prof gets a report and students can replay the lesson.

## My role: the prof's side

I'm Evan Sim. I worked on the prof-facing pages in Vue and the two-stage AI pipeline behind them, which turns individual help requests into one class-wide summary.

| Page | What it does |
| --- | --- |
| **Lesson editor** | Imports a project folder, skips files such as `node_modules`, and stores the rest as the lesson's starter code. Lessons stay hidden until the prof publishes them. |
| **Teach view** | Combines a live code editor and preview with class progress (done, slow down, help), the join QR code and the AI help summary. |
| **Session report** | Shows how many students loaded the prof's code at each checkpoint, and groups what they asked for help with. |

Some of these pages were built together with teammates.

### The AI help pipeline

```text
help request saved
   -> Postgres trigger calls analyze-help      one diagnosis per request, stored in the database
prof opens the teach view or presses Refresh
   -> summarize-help                           groups by checkpoint and category, then counts
   -> LLM writes a headline, explanations and teaching tips
```

**Design decisions**

- **Counting is deterministic.** The LLM must choose from a fixed set of categories, and anything else becomes `other`. Grouping and counting happen in TypeScript, so the model can't invent a number.
- **Asking for help never waits for the AI.** The trigger runs after the request is saved. If the model fails, the failure is stored and the request still reaches the TA.
- **The summary has a fallback.** If the LLM fails or hits its rate limit, the same groups are shown with rule-based text.
- **Prompts are kept small.** When there's an error, only the code around it is sent. Otherwise, only the files that differ from the class's checkpoint are sent.
- **Less personal data reaches the model.** Most code comments are removed first, because students may type their names there. The summary step receives diagnoses only, not names or code.
- **Access is checked on the server.** Only the database trigger can start an analysis, and only the course's staff can request a summary.

Code: [`analyze-help`](supabase/functions/analyze-help), [`summarize-help`](supabase/functions/summarize-help) and [`src/views`](src/views).

## Built with

Vue 3, Supabase (Postgres, Row Level Security, Realtime and Edge Functions), WebContainers to run student code in the browser, Groq for the AI, and Vercel for hosting.

## The team

Six of us built CodeAlong for IS216, a web development module at Singapore Management University (Section G2, Team T4). Each of us owned one area from start to finish, including its tests.

| Member | Main area | What they built | Also looked after |
| --- | --- | --- | --- |
| **Yew Ying Qi** | Live sessions and frontend platform | Starting, joining and ending a class, saving checkpoints, and the realtime updates that keep everyone in sync | App layout, routing, the shared UI kit, core pages and deployment |
| **Dylan Shuck** | Student workspace | The in-browser coding environment: installing and running projects, the terminal, live preview and error capture | The code editor, which the prof, replay and help pages also use |
| **Karin Tan** | Help and communication | Help requests and follow-ups, the TA queue and review page, Telegram messages and class announcements | The Playwright end-to-end test setup |
| **Tan Ray Yien** | Files over time | Local saving and autosave, catching up to the prof's code, class replays, and GitHub import and export | The file tree and the side-by-side code comparison |
| **Andric Ang** | Database and accounts | The database schema, Row Level Security policies, sign-up and roles, courses, and the data behind the class report | Demo data and reviewing everyone's database changes |
| **Evan Sim** | Prof's side | The lesson editor, teach view, session report and AI help pipeline | The join code and QR card |

We also worked across each other's areas, especially towards the end. The full breakdown is in our [workload split](docs/design/08-workload-split.md).

This repo comes from our [team repo](https://github.com/andrics-goons/WAD-dos) and keeps everyone's commits.

## More

- [Team guide](docs/team-guide.md): setup, tests, all demo accounts, known limitations and how each of us used AI
- [Design docs](docs/design/01-overview.md): how we planned it

I used Claude to learn how to connect the app to an AI model through Edge Functions, work through the grouping logic, debug, and review my approach.
