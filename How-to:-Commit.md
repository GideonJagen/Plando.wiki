# Commit messages
As inspired by [Chris Beams](https://chris.beams.io/posts/git-commit/), we will be using a commit message style that follows the following rules:

1. Separate subject from body with a blank line
1. Limit the subject line to 50 characters
1. Capitalize the subject line
1. Do not end the subject line with a period
1. Use the imperative mood in the subject line
1. Wrap the body at 72 characters
1. Use the body to explain what and why vs. how

# Pre-commit hooks
As inspired by [m1yag1](https://dev.to/m1yag1/how-to-setup-your-project-with-pre-commit-black-and-flake8-183k) and [LJ MIRANDA](https://ljvmiranda921.github.io/notebook/2018/06/21/precommits-using-black-and-flake8/) we will use a Black and Flake8 pre-commit structure to ensure that code style is consistent.
### How do I make sure that it runs?
1. First start by installing `pre-commit`, `black` and `flake8` using `pip install`, or if you like: `pip install -r requirements.txt`
2. Once you have the requirements installed, run `pre-commit install` in the project root. This will install pre-commit hooks, as specified in the `.pre-commit-config.yaml`.

Once all this is done, you can either run the pre-commits manually using `pre-commit run --all-files` in the project root.
Otherwise both `black` and `flake8` should be run when performing a commit.