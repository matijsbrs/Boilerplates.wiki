# Tips and tricks for GIT users
Basic git tips 'n tricks

### git clone
Clone / get a project from the iot-core repository. 

```bash
$ git clone https://github.com/matijsbrs/Boilerplates.git 
```

Clone / get a project which includes submodules.
> Note that the boilerplates project currently doesn't have submodules.
```bash
$ git clone --recursive -j8 https://github.com/matijsbrs/Boilerplates.git
```

### git Tagging
Git tags allow for tagging specific points in the repositories history. 
Git tags can be used locally and if pushed to the repository be used as a 'Tagged' version

list the tags:
```
$ git tag
v2.0.0
v2.0.1
v2.0.2
v2.1.0
v2.1.1
~
~
```text

using -l one can filter tags
```
$ git tag -l "v2.1*"
v2.1.0
v2.1.1
~
~
~
```text

To 'place' an annotated tag:

```
$ git tag -a v2.1.2 -m "minor updates and new features v2.1.2"
```

Creating a tags on the main repository.

```bash
$ git push origin <tagname>
$ git push origin v2.1.2
Counting objects: 19, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (14/14), done.
Writing objects: 100% (19/19), 8.17 KiB | 0 bytes/s, done.
Total 19 (delta 5), reused 0 (delta 0)
To git@github.com/matijsbrs/Boilerplates.git
 * [new tag]         v2.1.2 -> v2.1.2

```

### Credential.helper
If you push multiple times a day it can get a little cumbersome to retype your super secure 40 character password over and over again. 
A simple trick I use is the git credential helper. There are multiple ways to do this. In this example I'll show the permanent option and the cached option.

**The most stored option is: **

```bash
$ git config credential.helper store
```

It lets you store your credentials. But there is a catch. The credentials are stored in plain text in `~/.git-credentials` only secured by the file system. 
Which is not a good idea. 
If the security isn't and issue and long term storage is desired this can be used. 

The second option uses a cached storage:

```bash
$ git config credential.helper 'cache --timeout 28800'
```

This lets you also store your credentials but they are stored in cache and when used with `--timeout 'n seconds'` you can even set a timeout before you have to retype them. Quite a lot more secure than the store option. Personally I like a timeout of 28800 which is equal to 8 hours. but you can change it if you so desire or even omit the timeout all together. 

The credentials are stored as soon as you've entered them when pushing your code.

### Versioning / convention
v1.2.3 ( major.minor.build )

A major update
   Contains new features not compatible with the previous version.

A minor update
   Contains improvements and new features and is still fully compatible 
   with the previous version. 
   (eg no changes to the api for example)
  
A build update
    The build updates contain small updates tweaks en such. 
    These are fully compatible with the minor version.

## Fix a git detached head
When you get a message telling you, you are no longer attached to a branch. This usually is the result of you checking out a single commit in the history. (in this case previous to the HEAD release)

Fixing the problem is simple. 
Assuming you want to keep your changes do the following:

1. Create a temporary branch: `git branch temp`
2. Checkout the master / main branch: `git checkout main`
3. Now merge with the local branch: `git merge temp`
4. You can now push your changes. 

## Stop/start tracking changes of a file
In some cases it might be preferable to add a file to the repository but not track the changes made to the file. 
In this case putting the file in the .gitignore list isn't the solution. one can change the update index with the following command. 

```bash
git update-index --assume-unchanged [<file> ...]
```

When the file needs to be tracked again the following command will re-enable the tracking again. 

```bash
git update-index --no-assume-unchanged [<file> ...]
```


# Visualstudio 2022
Visual studio had great support for git, but some of the items are a bit hidden. 
This section contains some of the features I use. 

## Tagging in VS22
Got to the **team explorer -> Git Repository -> under your branch -> right click -> New tag** 

![new tag](https://github.com/matijsbrs/Boilerplates/blob/main/Resources/images/1.VS22.newtag.png)

Now go to: **Git changes -> three dots -> push all tags to origin**

![push tag](https://github.com/matijsbrs/Boilerplates/blob/main/Resources/images/2.VS22.pushtag.png)

Your tags are now pushed

![tags pushed](https://github.com/matijsbrs/Boilerplates/blob/main/Resources/images/3.VS22.pushed.png)
