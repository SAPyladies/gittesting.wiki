Welcome to the gittesting wiki!
If you want to use SSH follow these instructions: https://help.github.com/articles/generating-ssh-keys/
##### Add your code to this repo (for America): 

`git clone https://github.com/SAPyladies/djangotesting.git`

enter your github password

`cd djangotesting`

move all of your files into here

view your changes

`git status`

this should show you there are a bunch of new files but they are not yet added

`git add`

this should add all the new stuff, if it doesn't then `git add` each top level folder

ie: `git add my_folder`

Then commit it

`git commit -a`

dash a for add

then push it up

`git push`

##### Once master has code in it, you must branch

Assuming you have the repo cloned and you are in that folder and on master

`git pull origin master`

This ensures you are up to date with what is in master - always do this

`git checkout -b my_new_branch`

BOOM you are on your branch


`git status`

Should say: On branch my_new_branch

This branch is now just local so let's tell git about it, so that it shows up in the repo

`git push origin my_new_branch`



Now code some things

Are you ready to commit these changes?

`git status`

This way you can see every file you touched, if you added brand new files you need to 

`git add path/to/my/new_file.py`

You're almost ready to commit but just to ensure that you didn't put in something silly like debug, review what you are going to commit

`git diff`

This shows you what you will be committing - hit 'q' to escape this view

OK Now let's commit - you can commit and add and add a message with -am

`git commit -am 'My awesome commit message'`

Now this is like saving, this is saved now on the branch locally. It is not yet in the repo online though. So if 
your box is suddenly dropped in water, you lose this commit. So let's push it up to the repo online

`git push origin my_new_branch`

voila!

You can go see your commit in your branch online in github now.



