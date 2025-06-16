This page describes the workflow for working on the Creative Computing Cookbook Project and submitting development changes and updates. 

## Workflow for each feature

> [!NOTE]
> We'll eventually put the `dynamic` branch into `main` once the CI is modified to allow access to the database.

Generally it should go as follows:

1. Each contributor should have their own branch.
2. Before starting work, and at regular intervals thereafter, fetch from the main branch. Locally you can try to merge main branch into your branch (note the direction); on GitHub's web interface there should be a "sync from main" button.
3. Commit and push regularly so that the team (and you!) can keep track of your progress.
4. Once you're done, make a pull request. Describe your changes and link any issue that would be resolved by it. (TODO: PR template)
5. If there are conflicts, the team will resolve it together.
6. Request approval from me and Francis.

## Best practices

Each commit should contain complete changes, preferably only one. For example: if you wrote 3 components, then there should be 3 commits, each containing the definition of the component as well as places you applied the component at. The page should be fully buildable before and after each commit.

Consider using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit titles.

Personally I prefer using the Git interface in VS Code. I have not used the command line in the vast majority of cases.