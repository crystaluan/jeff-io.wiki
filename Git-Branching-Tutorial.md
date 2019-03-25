# Git Branching Tutorial

## Preface

Using git requires practice. But remember that it's very hard to mess things up. The magic of git is that most problems can be reversed. The whole point of using version control is that we can easily backup our code to a certain point. If something goes wrong, just ask Brandon or someone who has experiance with git. 

## What is branching?

> Image credits to Atlassian

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/branching_tut1.svg_cdnVersion_kx)

A branch represents an individual line of development. Since the robot can only have one `setup()` and `loop()` functions, if we want to test our methods we need to edit these functions. The problem arises when we have multiple users working on different features and testing it with `setup()`. When you push you will have to deal with conflicts of other users trying to also to merge there testing code.

**You can take advantage of branching when working on new features or bug fixes because it isolates your work from that of other team members.**

Once you are done working on a branch you can merge it into the `master` branch which is the offical releases.

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/branching_tut2.png)

* Each dot represents a commit.
* The purple line represents the `master` branch. This is where final versions of the code will be published.
* The yellow and blue lines represent `feature` branches. Where you take a copy of the master at a specific point and put your own commits in their own development lines. These changes will not appear in `master` until you merge the branch.

## How do I create a branch for my feature?

### Using Visual Studio Code to create branches

1. At the very bottom of the screen you can see the branch selector. It will show you which branch you are currently viewing. In the picture below you can see I am currently viewing the `master` branch.

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/branching_tut3.png)

2. To change or create a new branch, click the branch selector. Which will bring up a popup at the top of the screen to create or select a new branch. As shown below.

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/branching_tut4.png)

3. To create a new branch simply click **"Create new branch"**. Or to checkout another branch just switch to it.

4. It will then ask for the name of the branch. Give a descriptive name so you can easily find it.

5. Verify at the bottom of the screen to see if you are in your new branch that you just created. Any commits from this point forward will be published to this new branch.

You have just branched off from `master`.

### Using the terminal/command prompt to create branches

To create a new branch the command is:

`git checkout -b feature_name_here`

Done. If you want to switch back to the master branch you can use the following command:

`git checkout master`

## I finished my feature, how do I merge it into master?

Now that you have finished your commits in your isolated branch, you are now ready to merge all of your changes back into the main branch. 

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/branching_tut5.png)

### How to merge using Visual Studio Code

> Commit all of your changes to your isolated branch so you currently have no edits pending. Switch to the `master` branch by using the branch selector button at the bottom left of the screen. **Make sure to sync your changes before merging!!!**

1. Open the command palette by using the shortcut: `ctrl + shift + p` or right clicking the gear icon at the bottom left of the screen.

2. Once the window appears, type: `"Merge Branch"` and hit enter.

3. Now select the branch you would like to merge into `master`. 

**Remember: You need to be in the master branch. You are selecting the branch to merge into master! You should see "master" at the bottom left of the screen telling you that you are currently in the master branch.**

### Merge conflicts?!

Merge conflicts happen when git can't merge automatically and needs you to review the code before it goes in. Merging conflicts can be tricky since you have to make sure your code you are merging and the code that's already in the repository stays intact.

In the git sidebar in visual studio it will show you where all of the merge conflicts are found. You will notice when you click them it will show you the conflict in the code window:

![image](https://github.com/crystaluan/jeff-io/blob/master/wiki/branching_tut6.jpg)

The example above is merging a conflict in a web development environment. Above you will have options to accept your changes, accept incoming changes, accept both or review changes.

You will have to decide which version is the correct new one. Sometimes you will need to combine both so that everyones changes work. 

**It's important to retest your features after you complete a merge confict changes. Also to test any features that you may have broke while fixing the merge conflict.**

If you are unsure what to do at this point, ask Brandon or someone experianced with git to help resolve the merge conflict.

Once the merge conflict is completed you to commit and push the merge conflict fixes.