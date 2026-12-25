# Words you meet around code

**Covers:** Git, package, library, Markdown, compiler, bug, method, runtime

## Why these words matter {#overview}
When an agent reports what it did, it uses the everyday words of programming. You do not need to write code to direct an agent, but you do need to understand the report well enough to say yes or no. These eight words come up again and again.

## Git {#git}
Git is the most common version control tool. It saves snapshots of your project, shows what changed between them and lets you go back. When an agent says it committed something, it used Git to save a snapshot you can return to.

## Package {#package}
A package is a ready-made bundle of code that someone published for others to use. Installing one saves work, and it also means running code a stranger wrote. So check the name and the publisher before you accept a new one.

## Library {#library}
A library is a collection of ready-made code that your program calls to do a job, such as sending a web request or drawing a chart. Libraries usually arrive as packages. Each has its own names for things, which is where an agent sometimes guesses wrong.

## Markdown {#markdown}
Markdown is a simple way to format a plain text file. A line starting with # becomes a heading and a line starting with a dash becomes a list item. README files and agent instruction files are usually written in it.

## Compiler {#compiler}
A compiler turns the code people write into a form the computer can run. It catches mistakes in the grammar of the code. It cannot tell whether the program does what you wanted.

## Bug {#bug}
A bug is a mistake that makes a program behave wrongly: it crashes, shows the wrong total or forgets what you typed. Finding one early is much cheaper than finding it after people rely on the program.

## Method {#method}
A method is a function that belongs to a particular thing in the code. In response.json(), json is a method of response. A made-up method name is one of the commonest mistakes to look for.

## Runtime {#runtime}
Runtime is the time when the program is actually running. Some mistakes appear only then, for example when a file is missing or a list is empty. That is why reading code is not enough.

## A worked example {#example}
Suppose an agent writes: "I added a package for dates, called its format method and fixed a bug. The project compiles. I saved the work with Git."

1. A new package: who publishes it?
2. A method: does the library really have it?
3. It compiles: that says nothing about runtime. Run it with a real date.
4. Saved with Git: you can return to the earlier snapshot if the result is wrong.

## A common mistake {#mistake}
A common slip is to nod at words you only half understand. Ask the agent to explain the sentence in plain language, or ask it to show the line it means. A good answer takes seconds and keeps you in charge.

## Key points {#key-points}
- Git keeps the history of a project.
- Packages and libraries are other people's code; check new ones.
- A compiler finds grammar mistakes, not wrong behaviour.
- Some bugs appear only at runtime, so run the program.
