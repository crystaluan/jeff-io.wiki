## Adding a new file to the repo
1.  Open the terminal in Visual Studio Code (Ctrl + Shift + ) <br>
2.  Add your email and username to git <br>
`git config --global user.email "email@example.com"`
`git config --global user.name "Mona Lisa"`
3.  Update your local repo `git pull`
4.  Create your file
5.  Track file `git add <filename.txt>`
6.  Check status `git status`
7.  Commit changes `git commit` (you'll enter a VIM-style editor, enter ESC then :wq to quit)
8.  Check log `git log`
9.  Push your changes `git push`
<br>

## Commit message format
`Purpose: <insert purpose here> M: <list> D: <list> A: <list>`
<i>where M is files modified, D is files deleted, A is files added</i>
<br>
Example: `Purpose: add function to move robot forward/backwards for n sec M: robot_test.ino A: moveStraightBySec.ino D: none`
