# Jessalyn Article Illustrations

A personal Codex skill for turning Chinese or English articles, portfolio narratives, product methods, and abstract ideas into sparse editorial illustrations.

The visual system uses:

- a recurring short-haired female character;
- clean black wax-crayon linework;
- orange `#F26A21` as the only accent color;
- at least 45% meaningful white space;
- visual metaphors instead of diagram labels;
- simplified freehand objects with deliberately imperfect geometry.

## Install

Ask Codex to install the skill from this repository:

```text
Install the Codex skill from:
https://github.com/jessalynetc/jessalyn-article-illustrations
```

Or copy the repository into your local Codex skills directory:

```bash
git clone https://github.com/jessalynetc/jessalyn-article-illustrations.git \
  ~/.codex/skills/jessalyn-article-illustrations
```

Restart Codex if the skill does not appear immediately.

## Use

Invoke it explicitly:

```text
Use $jessalyn-article-illustrations to create one illustration for this article:
[paste article]
```

The skill can also be selected when asking for article illustrations, visual metaphors, shot lists, whitespace adjustments, or character/style consistency.

## Repository structure

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   ├── personal-character-reference.png
│   └── style-reference-freehand-crayon.png
└── references/
    ├── composition-patterns.md
    ├── personal-character-ip.md
    ├── prompt-template.md
    ├── qa-checklist.md
    └── style-dna.md
```

## Notes

The recurring character and style assets are personal references for this skill. No open-source license is currently granted.

The workflow was initially inspired by [ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) and was substantially redesigned around a different character, palette, line system, composition rules, and editorial purpose.
