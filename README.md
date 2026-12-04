# Claude Code workflow skills

Three small Claude Code skills that keep an AI coding agent honest: brief sub-agents properly, commit only reviewed and proven bytes, and never claim "done" without proof.

I run a small agency in Karachi, Pakistan, and I build almost everything with Claude Code. These skills come from my own daily workflow, cleaned of anything client-specific. Each rule exists because an agent got it wrong once.

| Skill | Use it when | What it stops |
|---|---|---|
| [`dispatch`](skills/dispatch/SKILL.md) | You send work to a sub-agent | Vague hand-offs and done claims with no evidence |
| [`commit-gate`](skills/commit-gate/SKILL.md) | An agent is about to commit | `git add .`, unreviewed code, red tests judged "unrelated", leaked secrets |
| [`verify-before-claiming`](skills/verify-before-claiming/SKILL.md) | An agent is about to say "done" | Reporting a hope ("captured 24 posts") as a fact |

## Install

Copy the skill folders into your project or your user skills folder:

```bash
git clone https://github.com/Hadijafri-AI/claude-code-workflow-skills /tmp/cc-skills
mkdir -p .claude/skills
cp -r /tmp/cc-skills/skills/* .claude/skills/       # run in your project root
# or, for every project:
mkdir -p ~/.claude/skills
cp -r /tmp/cc-skills/skills/* ~/.claude/skills/
```

Claude Code loads a skill when its description matches the task, or when you name it (`/dispatch`).

## Roman Urdu mein

Yeh teen skills Claude Code ko imaandar rakhti hain:

- **dispatch:** sub-agent ko kaam dene se pehle ek saaf brief file likho. Context, task, done kab, kaise check karna hai, kya wapas dena hai, kya mana hai.
- **commit-gate:** commit se pehle review, test aur sirf apni files stage. `git add .` kabhi nahi.
- **verify-before-claiming:** "ho gaya" bolne se pehle asal file kholo aur proof dikhao.

Install: upar wali command chalao, phir Claude Code mein `/dispatch` likh kar try karo.

## Status

Early. More skills and Roman Urdu guides will follow. Issues and pull requests are welcome.

## License

[MIT](LICENSE)
