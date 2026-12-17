## scenario in `bash`

>The `git pull` reported "Successfully rebased", because pull.rebase is enabled in my config. 
>That is why the history stays linear with no merge commit.

```bash
admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ ls
desktop.ini  git-practice/

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ git clone git@github.com:valleben/colab.git colab-first
Cloning into 'colab-first'...
warning: You appear to have cloned an empty repository.

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd colab-first/

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
        new file:   README.md

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   .gitignore
        modified:   README.md


admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git add .

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git commit -m "initial commit"
[main (root-commit) e187d3c] initial commit
 2 files changed, 2 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git push -u origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (4/4), 264 bytes | 264.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github-valleben:valleben/colab.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ cd ..

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ git clone git@github.com:valleben/colab.git colab-second
Cloning into 'colab-second'...
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 4 (delta 0), reused 4 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (4/4), done.

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd colab-second/

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   sample.md

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   sample.md


admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git add .

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git commit -m "add sample.md (colab-second)"
[main 54bf958] add sample.md (colab-second)
 1 file changed, 3 insertions(+)
 create mode 100644 sample.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git push -u origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 373 bytes | 373.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github-valleben:valleben/colab.git
   e187d3c..54bf958  main -> main
branch 'main' set up to track 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ cd ..

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd colab-first/

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git commit -a -m "README updated (colab-first)"
[main e09e6a7] README updated (colab-first)
 1 file changed, 3 insertions(+), 1 deletion(-)

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git push
To github-valleben:valleben/colab.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github-valleben:valleben/colab.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git pull
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 353 bytes | 58.00 KiB/s, done.
From github-valleben:valleben/colab
   e187d3c..54bf958  main       -> origin/main
Successfully rebased and updated refs/heads/main.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git log --oneline
3a66d63 (HEAD -> main) README updated (colab-first)
54bf958 (origin/main) add sample.md (colab-second)
e187d3c initial commit

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 364 bytes | 364.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github-valleben:valleben/colab.git
   54bf958..3a66d63  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git log --oneline
3a66d63 (HEAD -> main, origin/main) README updated (colab-first)
54bf958 add sample.md (colab-second)
e187d3c initial commit

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ cd ..

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd colab-second/

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git log --oneline
54bf958 (HEAD -> main, origin/main, origin/HEAD) add sample.md (colab-second)
e187d3c initial commit

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git pull
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 344 bytes | 57.00 KiB/s, done.
From github-valleben:valleben/colab
   54bf958..3a66d63  main       -> origin/main
Updating 54bf958..3a66d63
Fast-forward
 README.md | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git log --oneline
3a66d63 (HEAD -> main, origin/main, origin/HEAD) README updated (colab-first)
54bf958 add sample.md (colab-second)
e187d3c initial commit

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git fetch

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ git log --oneline --graph
* 3a66d63 (HEAD -> main, origin/main, origin/HEAD) README updated (colab-first)
* 54bf958 add sample.md (colab-second)
* e187d3c initial commit

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-second (main)
$ cd ..

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd colab-fir
bash: cd: colab-fir: No such file or directory

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd colab-first/

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git fetch

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git pull
Already up to date.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/colab-first (main)
$ git log --oneline --graph
* 3a66d63 (HEAD -> main, origin/main) README updated (colab-first)
* 54bf958 add sample.md (colab-second)
* e187d3c initial commit
```