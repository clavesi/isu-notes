---
tags:
  - Notes
  - MATH4240
---
# Lecture 02
## Unix
Basic UNIX commands
```shell
pwd                      # find out what directory you are in
ls                       # see what files you have in current directory
cd some/directory        # change directory
cp somefile newfile      # for copying one file to another
mv oldfile newfile       # for moving and renaming files
rm somefile              # remove a file
rm -r somedirectory      # remove recursively (used to delete directories)
mkdir newdirname         # create directory
more somefile            # use to scan through ascii files
vim somefile             # vi text editor to edit ascii files
emacs somefile           # emacs text editor to edit ascii files
```
**DANGER**: There is no simple undo in Unix. If you remove a file via `rm`, it will be gone forever. A better idea is to use `rm -i`, in which case you get a question asking if you really want to delete this file.
*NOTE*: Use tab-complete to reduce the amount of typing. Type only the firsrt part of a file or directory name, then press TAB to auto-complete the full name.
## VCS
### Server-Client Model
- Original style, still widely used (e.g., CVS, Subversion (aka SVN))
- One central repository on server
- ... todo
### Distributed version control (Git, Mercurial)
- When you `git clone` a repo, you get all the history (stored in `.git` directory)
- `git clone {REPO_URL} ISU-HPC` will make a complete copy of the repo and call it ISU-HPC
- Git commands:
	- `git add`
	- `git commit`
	- `git push`
	- `git fetch/pull`
	- `git merge`
- Hosted on different servers:
	- GitHub
	- Gitlab
	- Bitbucket
- advantages of distributed model
	- You can commit changes, revert to earlier version, examine history, etc, without being connected to server
	- Also without affecting anyone else's version if working collaboratively—can commit often while debugging
	- No problem if server dies, every clone has full history
## Python Example
- Hardware arithmetic units can add, subtract, multiply, and divide
- Other mathematical functions require software

For example, computing the square root of a number:

Using *numpy*
```python
from numpy import sqrt
sqrt(2.0) # 1.4142135623730951
```

Or we can make it ourself

Simple iterative approach (Newton's method to find root of $s^2-x$)
```python
s = 1.0 # or some better initial guess
for k in range (kmax):
	s = 0.5 * (s + x/s)
# where kmax is some max number of iterations
```
