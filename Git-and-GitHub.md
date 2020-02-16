## GitHub New Repo

From: [Adding an existing project to GitHub using the command line](https://help.github.com/en/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line)

1. Create a new repository on GitHub. To avoid errors, do not initialize the new repository with README, license, or gitignore files. You can add these files after your project has been pushed to GitHub.

2. Open Terminal.

3. Change the current working directory to your local project.

```
$ mkdir quizapp
$ cd quizapp/
```

4. Initialize the local directory as a Git repository.

```sh
$ git init
```

5. Add the files in your new local repository. This stages them for the first commit.

```sh
$ git add .
```

6. Commit the files that you've staged in your local repository.

```sh
$ git commit -m "First commit"
```

7. At the top of your GitHub repository's Quick Setup page, click  to copy the remote repository URL.

8. In Terminal, add the URL for the remote repository where your local repository will be pushed.

```sh
$ git remote add origin git@github.com:fcmendoza/quizapp.git
$ git remote -v
```

9. Push the changes in your local repository to GitHub.

```sh
$ git push -u origin master
```

## Get (Clone) a Repository

To get a remote repository of yours to a local directory run the following:

```
git clone https://github.com/fcmendoza/NodeApi.git
```

It will automatically add the remote as well.

```bash
C:\Projects> git clone https://github.com/fcmendoza/NodeApi.git
Cloning into 'NodeApi'...
remote: Counting objects: 23, done.
remote: Compressing objects: 100% (16/16), done.
remote: Total 23 (delta 4), reused 23 (delta 4), pack-reused 0
Unpacking objects: 100% (23/23), done.
Checking connectivity... done.
C:\Projects> cd .\NodeApi
C:\Projects\NodeApi [master]> git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
C:\Projects\NodeApi [master]> git remote
origin
C:\Projects\NodeApi [master]>
```

![image](https://cloud.githubusercontent.com/assets/904058/23885796/f37ae1b4-0832-11e7-89e3-131268d009a0.png)

## Start new repo from local

Say you already have a directory with code on you machine, how do you upload that to a new repo on GitHub?

1. First `git init` your project/repo folder (and it's also a good idea to include a `.gitignore` file before that)
2. Do these commands to create a repo and commit your initial changes:

```bash
$ touch .gitignore
$ echo '.DS_Store' >> .gitignore 
$ git init
$ git add .
$ git commit -m "Initial commit."
```

3. Create a new repo on GitHub or if you already have one, grab its url. For example `https://github.com/fcmendoza/gopher.git`
4. Add a remote to your local repo and push your changes. Run these commands to do so:

```bash
$ git remote add origin https://github.com/fcmendoza/gopher.git
$ git push -u origin master
```

Enjoy!

PD: if you want to check the git/repo configuration created after running all of those commands run the following to see what got set up.

```bash
$ git config --list --show-origin | grep git/config
file:.git/config	core.repositoryformatversion=0
file:.git/config	core.filemode=true
file:.git/config	core.bare=false
file:.git/config	core.logallrefupdates=true
file:.git/config	core.ignorecase=true
file:.git/config	core.precomposeunicode=true
file:.git/config	remote.origin.url=https://github.com/fcmendoza/gopher.git # remote called 'origin' pointing to GitHub's repo
file:.git/config	remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
file:.git/config	branch.master.remote=origin
file:.git/config	branch.master.merge=refs/heads/master
```

Or

```bash
$ cat .git/config
```

```ini
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
	ignorecase = true
	precomposeunicode = true
[remote "origin"]
	url = https://github.com/fcmendoza/gopher.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
	remote = origin
	merge = refs/heads/master
```
