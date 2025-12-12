# Branch management and workflow

Here, we describe how we handle branches. 

🚨🚨🚨 BE VERY CAREFUL WITH PROD BRANCHES. DO BACKUPS BEFORE CHANGING THEM. SEE [Docker Deploy](https://github.com/Aikon-platform/aikon/wiki/Docker-deploy) FOR MORE INFO. 

---

## Bare minimum


### Branches 

Minimally, an AIKON project should have 3 branches:

```
* main
* dev
* prod
```

- `main` is a stable and functionnal branch 
- `dev` is the local work where you do your work
- `prod` is the branch of the in-production instance of your AIKON app.

### Workflow

You work in `dev`, merge with `main` once it's done, then merge `main` into `prod` and from that put in production.

0. **Add the `gdiff` command to your `bashrc`**. It allows you to compare local changes in a branch with remote changes, before pulling => be certain that you won't create a mess when pulling.
    ```bash
    cat << 'EOF' >> ~/.bashrc && source ~/.bashrc
    function git_branch() {
        if [ -d .git ] || git rev-parse --git-dir > /dev/null 2>&1; then
            local branch_name=$(git branch 2>/dev/null | grep '^*' | colrm 1 2)

            if [ -n "$branch_name" ]; then
                echo "$branch_name"
            fi
        fi
    }

    alias gdiff='git fetch && git diff $(git_branch) origin/$(git_branch) -- ":(exclude)**/static/svelte/**"'
    EOF
    ```
1. **On `dev`**, do your changes
2. **Merge `main` into `dev`** once your changes are done (if there are conflicts, they will be in `dev` and not in `main`)
    ```bash
    # start from dev and checkout into main
    git checkout main
    # check what you'l pull
    gdiff
    # pull
    git pull origin main
    # checkout into dev and merge. if necessary, fix issues.
    git checkout dev
    git merge main
    # push your changes
    git push origin dev
    ```
3. **Create a pull request** to merge `dev` into `main`. There shouldn't be conflicts.
4. **Create a pull request** to merge `main` into `prod`. **Be careful with conflicts**. If there are conflicts, try to fix them locally and **not on your prod server**.
5. **Pull changes into `prod` on your production server**
    ```bash
    # start from your prod branch 
    # backup your prod branch into prod_legacy
    git branch -d prod_legacy  # delete the previous backup branch if necessary
    git checkout -b prod  # create a new backup branch
    git push -u prod_legacy  # push remotely
    git checkout prod  # swith back to prod branch
    # make sure you don't do a messy pull
    gdiff
    # pull changes
    git pull origin prod
    ```
7. **Build your dockers to update your production app**. See [Docker deploy guide](https://github.com/Aikon-platform/aikon/wiki/Docker-deploy)
