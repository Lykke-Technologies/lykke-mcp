# Lykke: your Canvas classes in ChatGPT and Claude

Lykke is the AI study companion for high school and college students at [getlykke.com](https://www.getlykke.com). It connects your own Canvas classes to the AI app you already use. Ask what's due this week, what an exam covers or what your syllabus says about late work, and the answer comes from your classes.

This page documents Lykke's MCP server, `https://api.getlykke.com/notes/mcp`. Lykke runs the server for you. Its code isn't published here.

## Is there a Canvas MCP server for students that doesn't need an access token?

Yes, Lykke's. You never make or paste a Canvas token. The [Lykke extension](https://www.getlykke.com/extension) for Chrome reads your classes while you're signed in to Canvas, and ChatGPT, Claude or another AI app then asks Lykke, not Canvas.

**One rule to check first.** [Canvas's API policy](https://www.instructure.com/policies/canvas-api-policy) covers every outside tool, ours included, with or without a token. It bars any that Instructure, the company behind Canvas, hasn't approved. Ask your school's Canvas administrator which tools students may use, and follow your course's rules on AI. Some colleges have a stricter rule of their own that comes first: [what we read on their pages](https://www.getlykke.com/tools/college-ai).

## How do I connect ChatGPT or Claude to Canvas?

1. Make a free account at [getlykke.com](https://www.getlykke.com).
2. On a computer, add the [Lykke extension](https://www.getlykke.com/extension) to Chrome, open Canvas and sync your classes.
3. Connect Lykke in your AI app. When it asks, sign in to Lykke and choose **Allow**.
   - **ChatGPT:** open [Lykke in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b116eff8e488191a18bd22d57da27b8) and select **+ Connect**. A free ChatGPT account works.
   - **Claude:** open [Lykke in Claude's connector directory](https://claude.ai/directory/getlykke) and select **Connect**. Claude's free plan works.
   - **Claude Code, Codex, Cursor, VS Code, Gemini CLI or another MCP client:** add `https://api.getlykke.com/notes/mcp` as a Streamable HTTP server. The steps for each app are in [mcp.md](https://www.getlykke.com/mcp.md).
4. Ask "What's due this week in my classes?" In ChatGPT, type `@` and pick **Lykke** first.

Step by step: [Connect Canvas to ChatGPT](https://www.getlykke.com/blog/connect-canvas-to-chatgpt) and [Connect Canvas to Claude](https://www.getlykke.com/blog/connect-canvas-to-claude).

## What can I ask?

Each of these pages shows a real answer from Lykke's own chat, asked with a demo student's made-up classes.

- [Which AI can tell me what's due this week?](https://www.getlykke.com/questions/what-is-due-this-week)
- [Can Claude read my syllabus?](https://www.getlykke.com/questions/can-claude-read-my-syllabus)
- [Can AI tell me what's on my exam from the syllabus?](https://www.getlykke.com/questions/what-is-on-my-exam)
- [What does my syllabus say about late work?](https://www.getlykke.com/questions/what-does-my-syllabus-say-about-late-work)
- [How do I study for a midterm with ChatGPT?](https://www.getlykke.com/questions/study-for-a-midterm-with-chatgpt)

All of them: [What can I ask AI about my classes?](https://www.getlykke.com/questions)

## Which tools does the server have?

These are the main ones for your classes. The full list, with notes, courses, flashcards and the job search, is in [mcp.md](https://www.getlykke.com/mcp.md).

| Tool | What it returns | Lykke plan |
|---|---|---|
| `get_lykke_overview` | What's due in the next 7 days and your Lykke plan. On a paid plan also recent notes, courses and flashcards due | Free |
| `get_upcoming_deadlines` | Homework and dated exams, soonest first | Free |
| `list_canvas_courses` | Your classes with their terms and the time of the last sync | Free |
| `list_canvas_assignments` | Every assignment: due date, points, description | Free |
| `read_study_context` | The Canvas page you pressed "Study this with Lykke" on | Free |
| `add_calendar_event` | A Google Calendar link with the event filled in, for you to save | Free |
| `list_canvas_announcements` | What your professors posted | Scholar Plus or Luminary |
| `list_canvas_files`, `read_canvas_file` | Your syllabus, slides and readings | Scholar Plus or Luminary |
| `search_notes`, `read_note` | Your notes in Lykke | Scholar Plus or Luminary |
| `get_due_flashcards` | Flashcards due for review | Scholar Plus or Luminary |

An account that has never had a trial gets seven days of Scholar Plus with its first question from an AI app. See [plans and prices](https://www.getlykke.com/pricing).

## How fresh are the answers?

A class updates when you open it in Canvas, at most every six hours. All of your classes update about once a day while you use Canvas on that computer. It isn't a live look into Canvas, so open the assignment itself before a big deadline.

## What doesn't it do?

- It writes nothing to Canvas. It can't hand in work, post or send messages there.
- It has no grades, no record of what you handed in and no Canvas inbox.
- The AI app never gets your Canvas sign-in. It only gets access to Lykke.

## How do I take the access back?

In Lykke, open **Settings → MCP Access → Connected apps** and choose **Disconnect**. It stops at once. More: [Can I take back an AI app's access to my classes?](https://www.getlykke.com/questions/take-back-access)

Privacy policy: [getlykke.com/privacy](https://www.getlykke.com/privacy). Questions: hello@getlykke.com.

---

Published by Lykke Technologies Inc., which isn't connected to the Swiss cryptocurrency exchange of the same name. Lykke isn't affiliated with, endorsed by or sponsored by Instructure, OpenAI or Anthropic. Canvas is a trademark of Instructure, Inc.

Last updated December 29, 2026.
