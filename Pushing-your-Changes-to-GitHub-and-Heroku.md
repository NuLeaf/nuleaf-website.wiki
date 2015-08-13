We'll be working with the [nuleaf-website repository](https://github.com/NuLeaf/nuleaf-website) again for this tutorial.

## Log in to Git on your computer
Open up the program "Git Bash" if you're on Windows or "Terminal" if you're on Mac/Linux. If this is your first time pushing to a git repository you need to configure a couple settings. Type in the following commands and replace anything specific to you (your name and email):
```
$ git config --global user.name "Your First and Last Name"
$ git config --global user.email your@email.com
$ git config --global push.default matching
```
If you get no confirmation or message back, it means it worked. Again, remember to actually put in your name and email. After you've done all these once, you do not have to do them again unless you want to change what you've set them to.

## Add your changes
Once you're done with that, you need to navigate to the directory you cloned earlier which in this case would be something like `~/Documents/GitHub/nuleaf-website`. If you're not already there and don't remember how to get there, type the following commands in:
```
$ cd
$ cd Documents/GitHub/nuleaf-website
```
The first `cd` will take you to your home directory if you're not already there. The second `cd` will change you to the folder where you cloned the nuleaf-website repository. If that folder is not in `Documents/GitHub/` you need to locate the folder and change the path in the above command accordingly.

Once you are inside the `nuleaf-website` directory, type this in:
```
$ git status
```
If you have already made changes, you should see some text in red. If you get a message saying something like "not a git repository", it means you're not in the correct folder. Make sure to `cd` into the correct folder before continuing on.

If you do not see text in red, make a change to a file inside the directory. This is what the red text signifies: changes in the entire local repository. When you want to push the changes, you have to add and commit them so that they will be logged. Type in the following:
```
$ git add -A
```
The **-A** tells git to add **All** changes. Check the status again to see that you've added the changes successfully:
```
$ git status
```
If you added the files correctly, you should see that the red text of the files you modified has turned green. Time to actually log these files!


## Commit and Push your files to GitHub
To commit (aka log) the files, type in the following but make sure to actually type in a commit message:
```
$ git commit -m "Your commit message"
```
Your commit message should be something descriptive of the changes you have made. It should not be too long and you should not modify too many things in a single commit. It's better to commit often as this will keep your log more detailed and easier to read. Keep your commits modular; if you have to include "and" or commas in your commit message, you probably have too many modifications in a single commit. For best practices, just remember the phrase: **"[Commit often, perfect later, publish once.](https://sethrobertson.github.io/GitBestPractices/)"**

Now you're ready to push to GitHub. Before you go on, you need to ask your team leader for **write access** to the GitHub remote repository you want to push to. Just ask your team leader to add you to the NuLEAF organization if they haven't already. Once that's done, you can type in the following command:
```
$ git push
```
You may be asked for your GitHub username and password so be sure to enter those in. Once you get your prompt back, check the repository you just pushed to (in this case, the [nuleaf-website repository](https://github.com/NuLeaf/nuleaf-website)) and click the "Commits" section on the top left. You should see a log with all the commits everyone has made, including yours if you were successful.

## Pushing to Heroku
If you want to see your changes on Heroku, follow the next few steps. Note that these steps **only** apply to the nuleaf-website repository. Also note that you should have already signed up for a Heroku account before continuing on.

First, contact your team leader so that they can give you write access to the Heroku remote repository. This is similar to the step where you asked your team leader for write access to the GitHub remote repository.

After they have added you, type in the following to add the Heroku remote:
```
$ git remote add heroku https://git.heroku.com/nuleaf.git
```
You only need to do this once after you've cloned the repository.

Next, after you have already made your commits and changes, push to the Heroku remote repository:
```
$ git push heroku master
```
Once this process is finished and you get your prompt back, open up your browser and go to <http://nuleaf.herokuapp.com/> to view your changes on Heroku. That should be it!

## Quick Summary
Here's a quick summary of the what order of your commands will look like:
```
$ git status
$ git add -A
$ git commit -m "Your commit message"
$ git push
$ git push heroku master
```