# Git Practice

This repository contains my Git and GitHub practice.

## Topics

- Git fundamentals
- Branching and merging
- Merge conflicts
- Git remote
- Git push, fetch and pull
- Git tags and releases

## How to Use

Clone the repository and explore the practice files and commit history:

```bash
git clone https://github.com/Baxtiyor96/git-practice.git
cd git-practice
git log --oneline --graph --all
git branch -a
```

Each topic above corresponds to commits and branches in the history, so `git log` and `git show <commit>` are the main way to study how a change was made.

## Examples

Common commands practiced in this repository:

```bash
# Create and switch to a new branch
git checkout -b feature/example

# Stage and commit a change
git add README.md
git commit -m "docs: update README"

# Push the branch and set its upstream
git push -u origin feature/example

# Fetch and pull the latest changes
git fetch origin
git pull

# Create and push a tag
git tag v1.0.0
git push origin v1.0.0
```

## Contributing

This is a personal learning repository, but suggestions are welcome:

1. Fork the repository.
2. Create a branch for your change.
3. Commit with a clear message.
4. Open a pull request describing what you changed and why.

## Author

Baxtiyor
