# TikTok 1K Imaginary Feedback Loop — Claude Code skill

This skill asks Claude Code to run a fictional TikTok-style audience-feedback and revision loop after creating or substantially revising a video. It explicitly does **not** post anything or claim real views.

## Install in a project

Copy the `tiktok-1k-loop` folder into your project's `.claude/skills/` directory:

```text
your-project/
└── .claude/
    └── skills/
        └── tiktok-1k-loop/
            └── SKILL.md
```

Claude Code can then use the skill as `/tiktok-1k-loop`. The skill description also makes it discoverable for relevant video-creation tasks.

## Make it run automatically after every video task

Skills are instructions Claude can invoke; merely installing one does not guarantee it runs after every task. To make the behavior explicit for the project, add this to the project's `CLAUDE.md`:

```md
After creating or substantially revising any video, invoke the `tiktok-1k-loop` skill before considering the task complete. This is an imaginary creative review only: never publish or claim real analytics.
```

The skill caps the loop at five rounds so it cannot iterate forever.
