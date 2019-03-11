## Changing and creating new branches

First and foremost, make sure you are in master, and pull from the repository to get the newest updated version of the project

1. If you use IntelliJ, navigate to the bottom of the page (there's a picture of an open padlock) and there's a clickeable field that says 'Git:' and probably master. 
    * If you use Eclipse you are fucked
2. To create a new branch, click the '+New Branch' and pick a suitable name (I propose we use feat/_featurename_ for new features, and maybe fix/_what you are fixing_ when fixing problems). After clicking "Ok" you're now in a new branch, a clone of the current master. 
    * If you want to go back to master, navigate back to the bottom of the page and click 'Git: _somethingsomething_', then choose 'master' under **Local Branches**, and _checkout_.

## Pushing and Commiting
1. If you want to push the branch to github for others to see (or edit), you need to **commit** the files you have changed first.
    * I don't know why, but someone told me it's smart to check out the three unchecked boxes (**reformat code**, **rearrange code** and **optimize import**), so do that 
    * Look over the files that show up, and uncheck or revert files you don't want to commit (also, make sure all files and folders we don't want to add to git are included in the .gitignore file, but this should already have been done)
    * Write a commit message - what you have changed or added
    * Commits are like a checkpoint, so if it's not a bad idea to do it more than once
2. Then you **push** to GitHub by pressing ctrl+shift+k and then push
3. If another person wants to open your branch in their editor, they need to navigate to master, pull, and then the branch can be seen under **Remote Branches** in the branch overview. To enter the code, you click the branch name, then checkout as... _branch name_

## Pull requests

If you think the code you have written is fully working, and you are finished with what you were doing, it's time to merge into master. You do this by creating pull requests.
1. On GitHub in the repository, there should be a page called 'pull requests'. Click this. The name of the branch you pushed should lie there, as well as a green button called "compare and pull request". Click this. 
    * Alternatively, click "New pull request" to create a new pull request 
        * I don't know how this works, but I think you need to choose the branch you want to merge
2. This will take you to a page that lets you open pull requests. Here you should write what changes you have done, maybe also why you have made them, and then create (or was it open?) pull request
3. If there are no merge conflicts we can merge the branches together. I think it's good to let someone else look over your code and merge the pull request, just to make sure all is ok
    * To see all pull requests, click 'pull requests'...
4. If the branch has been merged with master, and you don't think you will be working on it again, I think it's smart to delete it to avoid having too many branches visible. 
    * Click "Delete Branch" after the merging is complete

## Why should we do this
* Just do it