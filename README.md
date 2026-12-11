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
- **severance-helper**: Helps a US worker understand and respond to a severance offer after a layoff: covers the first few days, builds a dated timeline (21 or 45 days to review and 7 to revoke if 40+, COBRA 60 days), explains common clauses in plain words, lists what to gather, picks what to ask for, covers unemployment by state and tax basics, drafts polite emails, and prepares questions for an employment attorney. Every legal point cites a primary source. Not legal advice. Use when someone mentions a severance agreement, separation agreement, layoff package, release of claims, or being laid off.
- **offer-negotiation**: Helps a US job seeker negotiate a job offer: lays out every lever (base, sign-on, bonus, equity, level, start date, remote, severance terms), researches pay from public data like BLS wage statistics, writes short counter scripts, and handles competing offers and deadlines. Not legal or financial advice. Use when someone has a job offer, asks how to counter or negotiate salary, compares offers, or is asked for salary expectations.

## Connector

The plugin connects Claude to your Nice Work account at `https://niceworkjobs.com/api/mcp`. The first time Claude uses it,
you sign in to Nice Work and choose what Claude may read. Pay floor and private facts are off unless you
tick them. Disconnect any time from Settings → Claude in Nice Work.

Without the connector the skills still work: Claude asks you for the details instead.

Privacy: https://niceworkjobs.com/privacy
