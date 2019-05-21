Step 1 — Update Default Packages
Logged into your Ubuntu 18.04 server as a sudo non-root user, first update your default packages.
**sudo apt updat**

Step 2 — Install Git
**sudo apt install git**

Step 3 — Confirm Successful Installation
You can confirm that you have installed Git correctly by running this command and receiving output similar to the following:
**git --version**
Output
git version 2.17.1

Step 4 — Set Up Git
Now that you have Git installed and to prevent warnings, you should configure it with your information.

****git config --global user.name "Your Name"****
****git config --global user.email "youremail@domain.com"****

If you need to edit this file, you can use a text editor such as nano:

**nano ~/.gitconfig**
~/.gitconfig contents
[user]
  name = Your Name
  email = youremail@domain.com