# Git Worktree Practice

A repository for exploring and practicing Git Worktree workflows.

## Overview

Git Worktree allows you to check out multiple branches simultaneously in different working directories. This repository serves as a practice environment for understanding worktree concepts and operations.

## Quick Reference

```bash
# List all worktrees
git worktree list

# Create a new worktree
git worktree add ../repo-experiment-a feature/hermes-a

# Remove a worktree
git worktree remove <path>

# Prune stale worktree references
git worktree prune
```

## Current Worktrees

| Path | Branch |
|------|--------|
| `git-worktree-practice` | `main` |
| `repo-experiment-a` | `feature/hermes-a` |
| `repo-experiment-b` | `feature/hermes-a` |
| `repo-experiment-c` | `feature/hermes-c` |

## Resources

- [Git Worktree Documentation](https://git-scm.com/docs/git-worktree)
