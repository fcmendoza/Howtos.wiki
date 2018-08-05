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