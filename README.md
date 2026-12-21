# Usage Coach

Usage Coach is a skill for Claude that looks at how you use Claude and shows you how to get more out of it. Ask "Run usage coach" or "How can I use Claude better?" and Claude reads your own recent chats and gives you a short, private report:

- How you use Claude, and what you already do well
- What you're leaving on the table: requests that took extra rounds, things you keep retyping, jobs you redo by hand, features that fit your work, and loose ends
- One of your real requests rewritten as a "whole job": goal, situation, limits, what done looks like, and what to check
- Three small habits to try this week
- On later runs, what improved since last time

## What it does and doesn't do

- It is one instruction file, `skills/usage-coach/SKILL.md`. It has no code, no scripts, no connectors and no network calls.
- It runs only when you ask for it.
- It uses Claude's built-in chat search to read your own recent chats, in your own account. It sends nothing anywhere else.
- It talks about how you use Claude, not about you. No personality types and no guesses about your life.
- It leaves sensitive chats (health, money trouble, relationships, legal trouble, grief) out of the report unless you ask about them.
- It doesn't save the report, or any conclusion about you, to memory.
- It works best when "Search and reference chats" is turned on in Claude's settings (paid plans). Without it, the review sees only the current chat and your saved memory.

Full privacy policy: [PRIVACY.md](PRIVACY.md)

## Not affiliated with Anthropic

Usage Coach is a community plugin made by Wayne Hardin. It is not made or endorsed by Anthropic.

## License

MIT. See `LICENSE`.
