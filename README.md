# Team Claude Skills

Shared Claude Code custom slash commands for the team.

## Available Skills

| Command | Description |
|---|---|
| `/ns-py-project-setup` | Scaffolds a production-ready FastAPI Python project with full layered architecture, auth middleware, logging, Alembic, Docker, pre-commit hooks, and more |

## Setup (one-time per machine)

### Option A — Symlink (recommended, auto-updates on git pull)

```bash
# 1. Clone the repo
git clone https://github.com/nisarg-soni-ss/team-claude-skills.git ~/team-claude-skills

# 2. Symlink each skill into your personal Claude skills folder
mkdir -p ~/.claude/skills/ns-py-project-setup
ln -s ~/team-claude-skills/.claude/skills/ns-py-project-setup/SKILL.md \
      ~/.claude/skills/ns-py-project-setup/SKILL.md
```

To get future skill updates:
```bash
cd ~/team-claude-skills && git pull
```
Symlinks mean you get updates automatically — no re-linking needed.

### Option B — Direct copy (simpler, but manual updates)

```bash
git clone https://github.com/nisarg-soni-ss/team-claude-skills.git ~/team-claude-skills
mkdir -p ~/.claude/skills/ns-py-project-setup
cp ~/team-claude-skills/.claude/skills/ns-py-project-setup/SKILL.md \
   ~/.claude/skills/ns-py-project-setup/SKILL.md
```

Re-run the `cp` command whenever a skill is updated.

## Using a skill

1. Open any project in Claude Code
2. Type `/ns-py-project-setup` (or just `/ns` and hit Tab to autocomplete)
3. Claude will ask for your project name and preferences, then scaffold the entire project

You can also pass arguments directly:
```
/ns-py-project-setup my-api MyAPI "My awesome API"
```

## Adding new skills

1. Create a folder under `.claude/skills/<skill-name>/` with a `SKILL.md` inside
2. Commit and push
3. Team members get it on next `git pull`

## Structure

```
team-claude-skills/
└── .claude/
    └── skills/
        └── ns-py-project-setup/
            └── SKILL.md   # FastAPI project scaffolder
```
