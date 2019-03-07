## How

First and foremost, make sure you are in master, and pull from the repository to get the newest updated version of the project

1. If you use IntelliJ, navigate to the bottom of the page (there's a picture of an open padlock) and there's a clickeable field that says 'Git:' and probably master. 
2. To create a new branch, click the '+New Branch' and pick a suitable name (I propose we use feat/_featurename_ for new features, and maybe fix/_what you are fixing_ when fixing problems). After clicking "Ok" you're now in a new branch, a clone of the current master. 
    * If you want to go back to master, navigate back to the bottom of the page and click 'Git: _somethingsomething_', then choose 'master' under **Local Branches**, and _checkout_.
3. If you want to push the branch to git for others to see (or edit), you need to commit the files you have changed first. Then you push by pressing ctrl+shift+k
4. If you think the code you have written is fully working, and you are finished with what you were doing, it's time to merge into master. You do this by 
    * Creating a pull request for the branch you just pushed
        * I don't know exactly how this works but try create new pull request, choose your branch and do it
    * I think we should let pull requests be verified by one other person, not just you

## Why
* Just do it