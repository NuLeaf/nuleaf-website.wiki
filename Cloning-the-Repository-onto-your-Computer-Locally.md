We'll work with the [nuleaf-website](https://github.com/NuLeaf/nuleaf-website) repository for this tutorial. Head over to that repository by clicking the link. Once there, on the right side of the page you will see a section with the **checkout URL**. Copy that URL to your clipboard by pressing the button.

Once that's done. Open up the program "Git Bash" if you're using Windows or "Terminal" if you're using Mac/Linux. Once that's open, type this in:
```
$ cd
```
*Note that you do not type in the* `$` *sign. This sign just indicates something you need to type on the command line*  
This command will "**c**hange **d**irectory" to your home directory. To check what directory you are currently in, type in:
```
$ pwd
```
This command "**p**rints the **w**orking/current **d**irectory". Navigate to your `Documents` folder by typing in:
```
$ cd Documents
```
Next, make a directory for GitHub if there isn't one already. To check if there is one, type in:
```
$ ls
```
This command "**l**i**s**ts the files in a directory". If there is no directory named `GitHub` in your `Documents` directory, make one by typing in:
```
$ mkdir GitHub
```
This command "**m**a**k**es a **dir**ectory". Now, `cd` into that directory:
```
$ cd GitHub
```
Once you're in, it's time to clone the nuleaf-website repository into that directory. Type the following in and paste the url that you copied from before:
```
$ git clone https://github.com/NuLeaf/nuleaf-website
```

If you're successful, another directory should have been created in your `GitHub` directory named `nuleaf-website`. You can now edit these files on your computer! Once you're done editing, check out the next section for steps on how to push your changes to GitHub.