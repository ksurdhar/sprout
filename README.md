# sprout

Branch-centric git worktree manager that lets you swap between branches instantly via symlink, with auto-stashing and parallel development support.

## Install

```bash
# Clone and add to PATH
git clone git@github.com:ksurdhar/sprout.git ~/.sprout-cli
chmod +x ~/.sprout-cli/sprout
echo 'export PATH="$HOME/.sprout-cli:$PATH"' >> ~/.zshrc
```

Requires: `jq` (`brew install jq`)

## Quick Start

```bash
# Initialize a repo (one-time)
cd /path/to/your-repo
sprout init

# Create and switch branches
sprout add feature/new-thing --create
sprout use feature/new-thing

# Switch back (uncommitted changes auto-stash)
sprout use main

# Run commands on other branches without switching
sprout exec main -- npm test
```

## How It Works

After `sprout init`, your repo becomes a symlink:
```
/projects/myrepo -> /projects/.sprout/repos/myrepo/worktrees/main
```

When you `sprout use feature`, the symlink updates:
```
/projects/myrepo -> /projects/.sprout/repos/myrepo/worktrees/feature
```

Your editor sees the change instantly. Each branch has its own worktree with independent state.

## Commands

| Command | Description |
|---------|-------------|
| `sprout init [repo]` | Initialize repo for sprout management |
| `sprout add <branch> [-c]` | Add worktree for branch (`-c` creates branch) |
| `sprout use <branch>` | Swap to branch (auto-stashes uncommitted changes) |
| `sprout ls [--json]` | List all worktrees |
| `sprout where [--json]` | Show current active branch |
| `sprout exec <branch> -- cmd` | Run command in a branch's worktree |
| `sprout rm <branch> [-f]` | Remove a worktree |

## Use Cases

- **Dev server on one branch, code on another**: Run `npm run dev` on main, switch to feature branch to code
- **Parallel Claude Code instances**: Multiple agents work on different branches simultaneously
- **Quick branch comparison**: `sprout exec other-branch -- cat src/file.ts`

## License

MIT
