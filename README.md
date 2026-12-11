# Nice Work for Claude

Version 1.0.0. Built from the Nice Work app; don't edit by hand.

## Install

In Claude Code:

```
/plugin marketplace add mikegrowsgreens/nice-work-claude
/plugin install nice-work@nice-work
```

In the Claude app, add this repository as a plugin marketplace, then install **nice-work**.
Step-by-step instructions with screenshots: https://niceworkjobs.com/settings/claude

## Skills

- **nice-work-voice**: Writes job-search text (cover letters, resume bullets, outreach and thank-you emails, application answers, LinkedIn messages) in a plain human voice with no AI tells, using the same banned-word and format rules as Nice Work. Use whenever drafting, editing or checking anything a job seeker will send or post.
- **interview-thank-you**: Drafts short, specific post-interview thank-you emails, one per interviewer, from the job seeker's own interview notes (via the Nice Work connector when connected). Use after a job interview, or when someone asks for a thank-you or follow-up note to an interviewer.

## Connector

The plugin connects Claude to your Nice Work account at `https://niceworkjobs.com/api/mcp`. The first time Claude uses it,
you sign in to Nice Work and choose what Claude may read. Pay floor and private facts are off unless you
tick them. Disconnect any time from Settings → Claude in Nice Work.

Without the connector the skills still work: Claude asks you for the details instead.

Privacy: https://niceworkjobs.com/privacy
