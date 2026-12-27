# Hey, I'm Frank Bria 👋

I build AI development tooling, and I've spent 20+ years helping financial institutions decide which intelligent systems are worth betting on.

**By day:** Manager, Financial Systems at American Express — product owner for GL reconciliation and the data layer underneath finance operations. Data governance at a scale where "mostly right" isn't an option.

**By night:** Building in the agentic-coding space. [ralph-claude-code](https://github.com/frankbria/ralph-claude-code) grew to ~9.7k stars and 700+ forks, and running it in the wild taught me where AI development is actually heading: the loop is getting commoditized. The hard, valuable problems are now **upstream** (what are we building, and how will we know it's right?) and **downstream** (can we prove it works before it ships?).

**In a past life:** Co-founder and executive at fintech startups, and one of the creators of bank pricing-optimization technology (Nomis Solutions, SAP/Khimetrics, Earnix, Response Analytics). Industry analyst at Tower Group (now Gartner), telling banks which analytics/ML technology actually mattered and telling vendors what banks actually needed. Director/VP roles at US Bank and Truckstop.com. Author of [*Seven Billion Banks*](https://www.amazon.com/Seven-Billion-Banks-Personalized-Experience/dp/0985725435) on personalized banking.

---

## What I'm Building

### [CodeFRAME®](https://github.com/frankbria/codeframe) — *Think → Build → Prove → Ship*

AI agents write the code. CodeFRAME owns everything before and after.

- **Think** — guided requirements discovery → PRD → dependency-aware task breakdown
- **Build** — hands tasks to the coding agent you already use (Claude Code, Codex, OpenCode, Kilocode, or a built-in agent), with stall detection, retries, and batch runs
- **Prove** — **PROOF9**, nine verification gates where every captured failure becomes a permanent requirement future builds must satisfy
- **Ship** — `cf pr merge` only merges when proof passes

My working thesis: *code quality management starts with good requirements.* You can't prove something is right if you never wrote down what "right" means.

I write about this at **[Code & Context](https://lab.frankbria.com)** — AI-assisted development, proof over review, and building production-ready systems.

```bash
uv tool install codeframe-ai        # the cf CLI
```

PROOF9 also ships as a Claude Code plugin: `/plugin install proof9 --marketplace frankbria/codeframe`.

### [ralph-claude-code](https://github.com/frankbria/ralph-claude-code) — autonomous dev loops for Claude Code

The project that started it all: continuous autonomous development cycles with intelligent exit detection, rate limiting, and circuit breakers. With long-running goals now native in Claude Code, the loop itself is largely solved. The open question is the one Ralph users kept running into: *how do you know what the agent shipped is actually right?* That's where my attention has moved — **PROOF9**. Start with [PROOF9: Review the Statement, Not the Proof](https://lab.frankbria.com/posts/proof9-review-the-statement-not-the-proof/).

### [SheetPredict](https://github.com/frankbria/sheetpredict) — machine learning for analysts, not ML engineers

Upload a spreadsheet, walk through eight guided stages (profiling → cleaning → feature selection → AutoML → evaluation → predictions → API deployment), with plain-language explanations at every step. Next.js + FastAPI.

### On the workbench

- **Proof-native forge** — what would GitHub look like if PRs were built around proof obligations instead of code diffs, and agents worked in the fast lane alongside humans?
- **Formal math knowledge layer** — a declaration-centric contribution layer over Lean mathematics.

---

## The Other Stuff

I'm a mathematician at heart (MS Mathematics, MEng in Mechanical Engineering (Systems Engineering); algebraic topology and K-theory for fun) and teach college math as an adjunct instructor. Six Sigma Black Belt, MIT COO certificate.

I'm also a [composer](https://frankbriamusic.com) for film and media, a photographer, and I speak German fluently plus enough Russian, French, and Italian to get into trouble.

I hosted [The 6 to 7 Figures Show](https://open.spotify.com/show/0xcYcgrzcnsff0mkNX0fGh), a podcast on scaling consulting practices — the archive is still up, and something new is in the works.

---

## Let's Talk

I do advisory work on AI strategy, agentic development, and technical due diligence through [BSG (Bria Strategy Group)](https://frankbria.com).

- 🌐 [frankbria.com](https://frankbria.com)
- ✍️ [lab.frankbria.com](https://lab.frankbria.com) — Code & Context blog
- 🔗 [LinkedIn](https://www.linkedin.com/in/frankbria)
- 📬 [frank@frankbria.com](mailto:frank@frankbria.com)

---

> "I build intelligent systems — and help people decide which ones to bet on."
