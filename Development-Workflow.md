This page describes the workflow for working on the Creative Computing Cookbook Project and submitting development changes and updates. 

## Workflow for developing feature

### Overview of the development process flow

1. Each contributor creates their own branch from the `main` branch. (If you created your branch locally, make sure to push that branch into the repository so the team can also look at your changes)
2. Before starting work, and _at regular intervals thereafter_, `fetch` from the `main` branch. Locally you can try to merge the `main` branch into your local branch (note the direction: `main` -> `<your_local_branch>`); on GitHub's web interface there should be a "sync from main" button.
3. Commit and push regularly so that the team (and you!) can keep track of your progress.
4. Once you're done, make a **pull request**. Describe your changes following the pull request template and link any issue that would be resolved by it. (TODO: PR template)
5. If there are conflicts, the team will resolve it together. For more critical conflicts, a development team meeting should be set up to discuss conflicts and resolutions. 
6. Request approval from [@austinhuang0131](https://github.com/austinhuang0131) and [@franciscastro](https://github.com/franciscastro)

### Note
Alternatively, if you prefer, you can create 1 branch from `main` for each set of changes/features you want to make, then delete that branch after the PR is merged. This means you will not have to fetch from main branch before starting work.

## Best practices

1. Each commit should contain complete changes, preferably only one. For example: if you wrote 3 components, then there should be 3 commits, each containing the definition of the component as well as places you applied the component at. The page should be fully **buildable** before and after each commit.

1. Consider using [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit titles.

1. [@austinhuang0131](https://github.com/austinhuang0131): _Personally I prefer using the Git interface in VS Code. I have not used the command line in the vast majority of cases._