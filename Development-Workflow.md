This page describes how to work on the Creative Computing Cookbook and submit changes.

## Branching and sync

1. Create a feature branch from `main` and push it so others can view your progress.
2. Before starting work and at regular intervals, fetch `main` and sync it into your branch.
3. Prefer merging `main` into your branch (direction: `main` -> `<your_branch>`). GitHub also provides a "sync from main" button.

If you prefer, create one branch per feature, then delete it after the PR is merged. This avoids long-lived branches.

## Day-to-day workflow

1. Pull or sync from `main`.
2. Make small, reviewable changes.
3. Commit and push regularly so the team can follow progress.

## Pull request checklist

- Fill out the PR template with summary and motivation.
- Link related issues (use `closes #123` when applicable).
- Include screenshots or short screen recordings for UI changes.
- Make sure the site builds cleanly.

## Reviews and approvals

Request approval from [@franciscastro](https://github.com/franciscastro).

If there are conflicts, resolve them together. For critical conflicts, schedule a short team meeting.

## Best practices

1. Keep commits atomic and buildable.
2. Prefer [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit titles.
3. It is OK to use the VS Code Git UI (preferred by some contributors).