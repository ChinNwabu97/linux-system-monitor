# Troubleshooting Log: Reconciling Divergent Branches in Git


## Issue Summary

When attempting to sync a local Git repository on a Linux VM with a remote GitHub repository (git push / git pull), Git blocked the operation due to divergent branches—meaning both the local machine and the remote repository had separate, unshared commits.

## Root Cause

• Local commits: Changes were committed locally on the Linux VM (git commit).
• Remote commits: Changes existed on the remote GitHub repository (such as an initialized README.md or web edits) that had not yet been pulled down to the local VM.
• Because neither branch was a direct ancestor of the other, Git paused and required a reconciliation strategy before allowing a push or pull.

## Resolution Steps

1. Configure Rebase as the Pull Strategy
Set Git to rebase local commits on top of incoming remote changes rather than creating an extra merge commit:bash
git config pull.rebase true
Use code with caution.
(Note: Adding --global applies this setting across all repositories on the VM.)
2. Pull and Rebase Remote Changes
Downloaded the remote commits from GitHub and replayed local VM commits cleanly on top of them:bash
git pull origin main
Use code with caution.
3. Push Reconciled Commits to GitHub
Uploaded the updated, linear commit history to the remote repository:bash
git push -u origin main
Use code with caution.

## Key Takeaways

• Always initialize empty repos when migrating existing code: Creating a README.md or .gitignore on GitHub before pushing existing local commits creates an immediate branch divergence.
• Rebase vs. Merge: Using pull.rebase true keeps single-developer commit histories clean and linear without unnecessary merge commits, though pull.rebase false (merge) is preferred on shared team branches to avoid rewriting public history.
• Authentication: Modern GitHub workflows require SSH keys (git@github.com:...) or Personal Access Tokens (PAT) rather than standard account passwords.

