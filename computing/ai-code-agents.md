AI Code Agents
==============

* [Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/)
    * Loop Engineering aims to design loops that allow AI to work autonomously, evaluate results, and provide corrections. Repeatedly.

* [ponytail](https://ponytail.dev/) ruleset
    * > A ruleset that makes your AI coding agent write the least code that works — like a senior dev who's been paged at 3am one too many times.
    1. Does this need to exist? Speculative need = skip it. (YAGNI)
    2. Already in this codebase? Reuse the helper, util, or pattern that already lives here.
    3. Does the standard library do it? Use it.
    4. Native platform feature covers it? `<input type="date">` over a picker lib.
    5. Already-installed dependency solves it? Use it. Don't add a new one.
    6. Can it be one line? One line.
    7. Only then: the minimum code that works.


* [Im going back to writing code by hand](https://blog.k10s.dev/im-going-back-to-writing-code-by-hand/)
    * 'by hand' means no AI

* [Implementing a clear room Z80 / ZX Spectrum emulator with Claude Code](https://antirez.com/news/160)
    * How to prompt a 'clean room' AI to follow instructions to make a complex project. A full spectrum 48k emulator!

* [agents.md](https://agents.md/)
    * Think of AGENTS.md as a README for agents: a dedicated, predictable place to provide the context and instructions to help AI coding agents work on your project.

* [Why agents are bad pair programmers](https://justin.searls.co/posts/why-agents-are-bad-pair-programmers/)
    * > give up on editor-based agentic pairing in favor of asynchronous workflows like GitHub's new Coding Agent, whose work you can also review via pull request
    * > Continue to practice pair-programming with your editor, but throttle down from the semi-autonomous "Agent" mode to the turn-based "Edit" or "Ask" modes. You'll go slower, and that's the point. Also, just like pairing with humans, try to establish a rigorously consistent workflow as opposed to only reaching for AI to troubleshoot
    * > My advice to the AI tool-makers would be to introduce features to make pairing with an AI agent more qualitatively similar to pairing with a human.

* See [[ai-local]] for example of local code agent


* [Benchmarking GPT-5 on Real-World Code Reviews with the PR Benchmark](https://www.qodo.ai/blog/benchmarking-gpt-5-on-real-world-code-reviews-with-the-pr-benchmark/)

* [Vibe Coding as a Coding Veteran](https://levelup.gitconnected.com/vibe-coding-as-a-coding-veteran-cd370fe2be50) From 8-bit Assembly to English-as-Code
    * > they are fully useful and safe only if you know what you are doing and are able to check and (re)direct what they might be doing — or have been doing unbeknownst to you. You can trust them if you can trust yourself.
    * > And in this case, the gain in productivity is undeniable; at certain tasks it is easily 10X-100X in my opinion, like when you have to document the code, write unit tests, perform (not too complex) refactorings, write error messages, generate and capture exceptions, check the code for consistent and correct behaviour, code textbook or standard logic/algorithms/data structures, write a ton of boilerplate code, produce idiomatic source code… then rinse and repeat all of the above dozens of times…


* AI Assisted [Recompilation project for the game "Ogre Battle 64: Person of Lordly Caliber"](https://github.com/lfarroco/ogre-battle-64-recomp)
    * Took the N64 bytecode and makes a compilable (`c`?) equivalent that uses native graphics hooks


[ai-local]: ai-local.md "AI Local"

