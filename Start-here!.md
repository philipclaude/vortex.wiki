### Welcome to `vortex`!

To get started, please go through the checklist below:

- [ ] If you haven't previously added an SSH key to your GitHub account, follow the instructions for **[Generating a new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key)**. Then add your SSH key to your account using the instructions for **[Adding a new SSH key to your account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account#adding-a-new-ssh-key-to-your-account)**.
- [ ] Read through the main `README.md` file, run all the examples and visualize the resulting meshes. This step will take quite a while. Once you have one of the examples in **Example 9** running, go to the next step (since these examples take a few hours to run).
- [ ] Create your first Pull Request (PR) by adding your name to the list of Contributors at the end of `README.md`. See the [section below for information on using `git`](https://github.com/middleburygcl/vortex/wiki/Start-here!#using-git-and-creating-your-first-pull-request-pr).
   - [ ] In general, you should include three sections in each PR description: **Summary**, **Testing** and **TODO**. For your first PR, you can leave the **Testing** and **TODO** sections empty.
   - [ ] Request a review from someone.
   - [ ] Have a look at the "Files changed" tab and make sure the additions (+) and deletions (-) are what you're expecting.
   - [ ] Click on the "Checks" tab and click around to see what happens whenever a PR is created:
        - [ ] Find where the formatting check is done.
        - [ ] Find where the test files are created.
        - [ ] Find where the unit tests are run.
        - [ ] Find the coverage percentages for "lines" and "functions".
        - [ ] Find the complete unit test output.
   - [ ] If you need to make any changes, stage-commit-push and notice that all the checks will run again.
   - [ ] If everything looks good, click the "Squash and merge" button. You can optionally edit the commit message that will be used when the branch is merged into `main`.
   - [ ] Note that your branch will now be deleted automatically.
- [ ] [Pick an issue](https://github.com/middleburygcl/vortex/issues) with the label **good first issue**, add some code and create another PR! This task can be done in parallel with the next one about running timing experiments.
- [ ] I would also recommend running some timing experiments to (1) get a sense of how long it takes to run `vortex` on your computer and (2) to practice generating experimental results. This could include running some of the examples described in the README, saving the timing data and then plotting it (e.g. using `matplotlib`), usually on a log-log scale. I would recommend writing a script (perhaps a `Python` script) which calls the `vortex` executable for various inputs. Here are some experiments you can try:
    1. Time how long it takes to create a Voronoi diagram in a square and a sphere for various numbers of sites, i.e. run Examples 3 and 4 changing the `--n_points` parameter (maybe up to 10 million). The console output for these examples includes the time to create a Voronoi diagram and the time to build and query the kdtree to retrieve the nearest neighbors. Try to parse the output (within your script) to retrieve the data you want to plot.
    2. Similar to Experiment 1, but only use a sphere (Example 4). This time, however, compare how long it takes to calculate a Voronoi diagram (for various `--n_points`) when the point reordering method changes. In other words, compare `--reorder morton` and `--reorder none`, breaking down the nearest neighbor and Voronoi diagram calculation times.
    3. Compare how long it takes to create a Voronoi diagram on a sphere (for various numbers of `--n_points` in Example 4) versus an approximation of a sphere (i.e. using the `--domain icosahedron --n_subdiv 3` option in Example 5). For the latter, try changing the number of icosahedron subdivisions using the `--n_subdiv` option (maybe up to 8). Again, do this for various `--n_points` and parse the console output to retrieve the data to plot.

### Using `git` and creating your first Pull Request (PR)

The following instructions assume you are at the root of the `vortex` repository.

Assuming you have cloned the repository, the first step is to create a branch. We'll make some changes in this branch and then request to merge these changes into the `main` branch. Replace `name` with your name (e.g. Philip would use `philip-add-contributor`).

```sh
git checkout -b name-add-contributor
```

Open the `README.md` file (e.g. in VS Code). Scroll to the bottom and add your name somewhere in the middle of the list of contributors (with a link to your GitHub profile) - don't add your name to the beginning or end of the list. Save your changes and now we'll follow the **add-commit-push** steps. This is the general workflow for saving your changes in the repository: `add`, `commit` and `push`.

The first step is to tell `git` that we want to "stage" our changes for the next commit. This is done with the `add` subcommand:

```sh
git add README.md
```

If you've made changes in multiple files, you can list all those files here. Now we will commit them, which is like saving your changes in your **local** branch. You'll also need to provide a "commit message" (try to be concise but descriptive):

```sh
git commit -m "added my name to the list of contributors"
```

**Note:** You can stage-and-commit all in one command using:

```sh
git commit -a -m "some commit message"
```

The `-a` tells `git` to stage everything that is different from the current branch. However, if you create a new file, you'll need to `add` it first.

Now, we can "push" the changes to the remote repository on GitHub:

```sh
git push
```

`git` will tell you that you need to specify the name of the remote branch, and will recommend a name, something like (replacing `name`):

```sh
git push --set-upstream origin name-add-contributor
```

Now, navigate to the [`vortex` repository on GitHub](https://github.com/middleburygcl/vortex). GitHub will detect your recent push and will ask if you want to create a pull request (in the banner at the top). Click the "Compare and pull request" button and then go back to the list at the beginning of this Wiki page.

#### Getting recent changes from `vortex` and starting a new branch

Whenever you want to start a new branch, first checkout the `main` branch and get the latest changes (from the remote repository):

```sh
git checkout main
git pull
```

You might need to tell `git` which strategy to use when pulling changes from the remote (only needs to be done once):

```sh
git config --global pull.rebase true
```

Then try to `git pull` again. Now your `main` branch will up to date with the remote repository on GitHub. You can then create a new branch and work from there.

Other useful `git` subcommands to know about: `branch`, `status`, `log`, `diff`, `fetch`, `stash`. The first four (`branch`, `status`, `log`, `diff`) are purely informative whereas the last two (`fetch`, `stash`) will affect your working tree. 
