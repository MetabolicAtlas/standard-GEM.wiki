#### Implementation
First, choose a workflow framework that makes the validation process easy to follow.  
Then, implement the steps below locally, within the chosen workflow framework.

1. Use the GitHub API to find all repositories that are tagged with `standard-GEM` and not named `standard-GEM`
1. For each repository found:
- using GH raw, download the `.standard-GEM.md` file from the `master` and `develop` branches
- for each, compare with the `standard-GEM` releases
- comparison should be done by diff, with the only differences being changes from `[ ]` to `[x]`. Other differences should be seen as not matching the standard.

The output should be saved in a format that is easy to parse - useful when presenting the status on a website.  
Lastly, migrate the workflow to a GH Actions workflow.