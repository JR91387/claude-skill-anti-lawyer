<img alt="anti-lawyer: a judge's wig dropped in a wastebasket" src=".github/brand/banner.jpg">

For when your AI starts talking like a lawyer. It drops the disclaimers, the what-ifs and the "consult a professional" advice, and answers the question you asked. A serious risk still gets mentioned, in one sentence, once.

## Example

The names and numbers here are made up.

**You:** Can I use an MIT-licensed icon set in an app I sell?

> ~~That depends on many factors. I’m not a lawyer, and this isn’t legal advice. If the icons were changed, or if your state treats licenses differently, then the answer may vary. You should consult an attorney before going any further…~~

**You:** `/anti-lawyer`

> Yes. The MIT license allows commercial use.
>
> Include its copyright and license text with your app. An About screen works.
>
> It doesn’t cover trademarks, so any company logos in the set still belong to those companies.

## Install

Copy `SKILL.md` into a folder named after the skill, inside your AI tool's skills folder. For Claude Code:

```bash
mkdir -p ~/.claude/skills/anti-lawyer
cp SKILL.md ~/.claude/skills/anti-lawyer/SKILL.md
```

Start a new session to pick it up.

## Use

Type `/anti-lawyer`, or ask for what it does in plain words.

## License

[MIT](LICENSE)
