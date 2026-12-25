# Where software runs and what protects it

**Covers:** production, database, server, sandbox, auto mode, context file, pseudocode, conflict

## Why these words matter {#overview}
An agent does not only write text. Its commands act on real places: your files, a database, a server that other people use. Knowing what those places are called helps you judge how risky a request is before you approve it.

## Production {#production}
Production is the live version of your software, the one real users rely on. A mistake there reaches people and their data. Keep agents working on a copy, and move changes to production only after you have checked them.

## Database {#database}
A database is an organised store of data, such as customers or orders. Version control keeps your code, not the rows in a database. Deleting data there may be permanent unless you have a backup.

## Server {#server}
A server is a computer or program that answers requests from others, for example a web server that sends pages. When your app runs on a server, changing that machine affects everyone who uses the app.

## Sandbox {#sandbox}
A sandbox is a closed space that limits which files and websites a command can reach. If something goes wrong inside it, less can be damaged. It lowers risk and does not remove the need to review.

## Auto mode {#auto-mode}
Auto mode is a Claude Code setting in which a separate safety check reviews actions instead of asking you each time. It means fewer interruptions. It is not a guarantee, so know when it is on.

## Context file {#context-file}
A context file holds the lasting rules of a project: how to run tests, naming habits, things never to touch. CLAUDE.md and AGENTS.md are examples. The agent reads it, so you do not repeat yourself.

## Pseudocode {#pseudocode}
Pseudocode describes a program step by step in rough, everyday words. If your request reads like pseudocode, you are doing the programming yourself. Often it is enough to state the result you want.

## Merge conflict {#conflict}
A conflict happens when two sets of changes touch the same lines and Git cannot decide which to keep. Read both versions before choosing, or ask the agent to explain the difference first.

## A worked example {#example}
You ask an agent to add a discount field to a shop.

1. It plans to change the database. Make sure a backup exists.
2. It wants to run a command on the server in production. Say no and use a test copy.
3. Auto mode is on, so check which mode you are in before leaving it alone.
4. A conflict appears when you merge. Read both sides, then decide.

## A common mistake {#mistake}
A common slip is treating every approval the same. A command that lists files and a command that changes a production database look alike in a terminal. Read the target before you say yes.

## Key points {#key-points}
- Production is what real users see; change it last.
- Version control does not back up your database.
- A sandbox limits damage; it does not replace review.
- Put lasting rules in a context file.
