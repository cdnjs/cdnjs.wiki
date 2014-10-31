Due to the amount of libraries of cdnjs, the repository has a very big size. Because of this some might find it difficult or time and resource consuming to carry out normal git tasks, such as cloning and commiting.

This page is a guide to cloning only some folders of cdnjs using a sparse checkout.

1. If you haven't already, fork cdnjs on GitHub, so you can push commits on your fork.
2. Open a terminal in your computer (with git installed)
3. Run `git init cdnjs`
4. `cd cdnjs`
5. `git remote add -f origin https://github.com/YOURUSERNAME/cdnjs.git`
6. `git config core.sparsecheckout true`
7. Add the folders you'd like to download in `.git/info/sparse-checkout`:
 * `echo "ajax/libs/library-name/" >> .git/info/sparse-checkout`
 * `echo "ajax/libs/another-one/" >> .git/info/sparse-checkout`
8. `git pull origin master`

Now you can make your changes / add a new library. Make sure that the folder you are working on has been included in step 7, or it will be igonred in commits.

*Source: http://stackoverflow.com/a/13738951/3077735*