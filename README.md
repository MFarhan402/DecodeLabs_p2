# DecodeLabs_p2

This repository demonstrates how to initialize a Git repository and push your first commit to GitHub. 

## Task Explanation for Beginners

Here is a step-by-step breakdown of what the commands do:

1. **`echo "# DecodeLabs_p2" >> README.md`**: This command creates a new file called `README.md` and writes the text `# DecodeLabs_p2` into it. `README.md` is a standard file used to describe a project.
2. **`git init`**: Initializes a brand new, empty Git repository in the current folder. This allows Git to start tracking changes to your files.
3. **`git add README.md`**: Stages the `README.md` file. Staging is like telling Git, "I want to include the changes in this file in my next save."
4. **`git commit -m "first commit"`**: Takes a snapshot of your staged files (saves them) with a message "first commit" so you know what changed.
5. **`git branch -M main`**: Renames the default working branch to `main`.
6. **`git remote add origin https://github.com/MFarhan402/DecodeLabs_p2.git`**: Links your local Git repository to a remote repository hosted on GitHub. `origin` is just a shorthand name for that URL.
7. **`git push -u origin main`**: Uploads your local branch (`main`) to the remote repository (`origin`). The `-u` remembers this link so next time you can just type `git push`.
