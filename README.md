PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git init 
Initialized empty Git repository in C:/Users/kupatadze.nanuka/Desktop/gitgamoda1/.git/
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git status
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git add .   
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git commit -m "added index.html"
[master (root-commit) 84698bb] added index.html
 Committer: ნანუკა კუპატაძე <kupatadze.nanuka@students.gov.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 15 insertions(+)
 create mode 100644 index.html
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git remote add origin https://github.com/nanukakupatadze1711-del/Gamocda.git
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git status
On branch master
nothing to commit, working tree clean
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git push -u origin master
info: please complete authentication in your browser...
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 20 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 472 bytes | 472.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/nanukakupatadze1711-del/Gamocda.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git log
commit 84698bb8ef766946f7aea93a11f6e09f6066e42d (HEAD -> master, origin/master)
Author: ნანუკა კუპატაძე <kupatadze.nanuka@students.gov.ge>
Date:   Thu Dec 24 11:57:39 2026 +0400

    added index.html
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git status
On branch master
Your branch is up to date with 'origin/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git add .
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git status
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   README.md

PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git commit -m "added readme file"
>> 
[master 38be4cb] added readme file
 Committer: ნანუკა კუპატაძე <kupatadze.nanuka@students.gov.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 README.md
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git push
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 20 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 324 bytes | 324.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/nanukakupatadze1711-del/Gamocda.git
   84698bb..38be4cb  master -> master
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git config --global user.name "Nanuka Kupatadze"
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> git status
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
PS C:\Users\kupatadze.nanuka\Desktop\gitgamoda1> 