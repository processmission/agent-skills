# Process Mission Agent Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![skills.sh](https://skills.sh/b/processmission/agent-skills)](https://skills.sh/processmission/agent-skills)

This repository contains Agent Skills maintained by the Process Mission team, providing reusable expertise and workflows for AI coding agents specialized for Operating System development.

## Install with npx skills

```bash
# List available skills
npx skills add processmission/agent-skills --list

# Select and install skills interactively
npx skills add processmission/agent-skills
```

## Manual installation

```bash
git clone https://github.com/processmission/agent-skills.git
cp -R agent-skills/skills/<skill-name> ~/.codex/skills/
```

Replace `<skill-name>` with a skill directory name. For other agents, copy it to that agent's Skills directory.

## Skills

| Skill category | Description |
| --- | --- |
| [Interactive GDB debugging](skills/interactive-gdb-debugging/SKILL.md) | Drive persistent GDB sessions safely through tmux for local, remote, QEMU, and core-dump debugging. |
| [Zephyr agent skills](skills/zephyr/README.md) | Reusable skills for Zephyr development, debugging, exploration, patch review, and safety evidence. |
| [Technical documentation translation](skills/docs-translate-zh/README.md) | Full-article English-to-Chinese translation, bilingual terminology, review, and Sphinx publishing verification. |
| [De-AI writing](skills/de-ai-writing/SKILL.md) | Mark and remove Chinese and English AI writing tics with table-driven rules, unlisted-repetition discovery, a claim diff that blocks paraphrase, and agent review. |
| [Promo video](skills/promo-video/SKILL.md) | Frame-exact promo and comparison videos rendered from code and real data: a requirements discussion and creative brief, a fact-checked storyboard, a per-film motion plan composed from a GSAP transition and effect library, 1080p or 4K output, an original score in a style chosen with the requester (eleven styles rendered with Csound synths and SoundFont instruments) on a shared bar grid, picture and audio QA, covers, and a Process Mission watermark by default. |
| [Review Me](skills/review-me/SKILL.md) | Design-first, implementation-last layered review from top-level architecture and functional safety perspectives for software, systems, and other constrained engineering work: skips concrete implementation details upfront, plans a top-down review order and per-layer inputs, reviews one layer at a time for design intent, boundary trade-offs, safety or risk invariants, hardcoding, dirty workarounds, dead elements, and architectural rot, confirms each layer before advancing, and inspects concrete details last. |

## Star History

<a href="https://www.star-history.com/?repos=processmission%2Fagent-skills&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=processmission/agent-skills&type=date&theme=dark&legend=top-left&sealed_token=jzAUrMS_qGfKPrCNcxvxmc-coZVVqFtHbSJ9jeKuEEdBksiaGN-RVD3cLDCOMBW00eo8Tl_xUuATrIX-LMLq6H3H4nwpEGflt3p2wsZDIo64SEHyyss-TDPg3P96hU-1gXtO10E5CcczrGfZgPhBnJvT0k3LCQA7dMqE4ezktYojDiwaDjWo68IGVFWG" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=processmission/agent-skills&type=date&legend=top-left&sealed_token=jzAUrMS_qGfKPrCNcxvxmc-coZVVqFtHbSJ9jeKuEEdBksiaGN-RVD3cLDCOMBW00eo8Tl_xUuATrIX-LMLq6H3H4nwpEGflt3p2wsZDIo64SEHyyss-TDPg3P96hU-1gXtO10E5CcczrGfZgPhBnJvT0k3LCQA7dMqE4ezktYojDiwaDjWo68IGVFWG" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=processmission/agent-skills&type=date&legend=top-left&sealed_token=jzAUrMS_qGfKPrCNcxvxmc-coZVVqFtHbSJ9jeKuEEdBksiaGN-RVD3cLDCOMBW00eo8Tl_xUuATrIX-LMLq6H3H4nwpEGflt3p2wsZDIo64SEHyyss-TDPg3P96hU-1gXtO10E5CcczrGfZgPhBnJvT0k3LCQA7dMqE4ezktYojDiwaDjWo68IGVFWG" />
 </picture>
</a>

