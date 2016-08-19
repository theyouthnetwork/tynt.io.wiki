## Why though?
A local development environment is recommended when developing for TYNT's WordPress because:
- You can develop offline/no internet
- Mistakes you might make during dev won't affect anyone
- We've set up a continuous integration and deployment capability
- You get the speed and practicality of developing from your own machine

This provides clear benefits compared to developing over a remote SSH link (requires internet and firewall circumvention) or heaven forbid, developing on the live website. 

The rest of this guide explains how to setup your local WordPress dev environment, checking out the TYNT WordPress theme, and our Git collab development conventions.

## Steps

1. Install VCCW
2. Connect to TYNT's GitHub repo
3. ???
4. Profit

## Installing VCCW for WordPress dev
[VCCW](http://vccw.cc/) is a Vagrant-based WordPress development solution that's neatly packaged for us. Awesome!

Follow the "Getting Started" instructions on the homepage to get VCCW installed, it is pretty clear and straightforward.

> *Note*: As of Aug 2016, a Vagrant 1.8.5 bug means that your install will hang. [Read this](https://github.com/vccw-team/vccw/issues/125) for a fix. Maybe by the time you read this, Vagrant 1.8.6 will have dealt with this.

Host file setup (vccw.dev) is recommended for this project, as it'll be used in this documentation, and allows us to somewhat mutually copy-and-paste local dev URLs.

### Tips for VCCW on Windows

1. Install [Git for Windows](https://git-scm.com/download/win)
2. Go to your [Advanced System Settings](http://www.howtogeek.com/school/using-windows-admin-tools-like-a-pro/lesson7/)
3. Click the button that says  "Environment Variables..."
4. Select the line under "System Variables", which starts with "Path"
5. Whack the following section to the end: `C:\Program Files\Git\usr\bin`  (including a semicolon separator, if you're using < Win10)
6. Now you should be able to use all of the MINGW packaged binaries from your command prompt/PowerShell. E.g. you will be able to randomly SSH to things from your command prompt. This is a prerequisite for using `vagrant ssh`.


## Setup GitHub and local repository

### SSH authentication using a keypair
I assume you're familiar with [creating SSH keys and setting them up for GitHub usage](https://help.github.com/articles/generating-an-ssh-key/).

You'll want to navigate to where your VCCW folder is, then open up a terminal/command prompt at this location (Tip for Windows: SHIFT + Right Click on the Windows Explorer whitespace).

At this folder location, type `vagrant ssh`. Or if this is shit and doesn't work, try SSH-ing with your fave tool into vagrant@vccw.dev, password *vagrant*.

Assuming you've already loaded the public key into your GitHub Account > Settings, now copy the private key into your Vagrant: 

    cd ~/.ssh
    cat > tynt_id_rsa   # and now copy and paste the private key, press enter, then Control+D
    chmod 600 tynt_id_rsa

Then create a file at *~/.ssh/config* and chuck the following:

    Host github.com
      IdentityFile ~/.ssh/tynt_id_rsa

And ensure the same restrictive perms on the `config` file

    chmod 600 config

Now your GitHub will behave and automagically use this SSH file as your GitHub SSH key.

### Pull into your repository

You'll need to go to the WordPress folder on the VCCW instance, initialise it, set the remote, then do a pull.

    cd /var/www/wordpress
    git init
    git remote add origin git@github.com:theyouthnetwork/tynt.io.git
    git pull origin staging    # Pull staging as a starting point
    git checkout -b staging
    git checkout -b dev/<your name here or whatever>

Whenever you have something that's staging-ready, then merge your dev branch into staging, and push to the remote. We have configured some webhooks and listeners which will auto-update https://stage.tynt.io whenever a push to staging is made.

    git checkout staging
    git merge dev/<your name here or whatever>
    git push origin staging

### $$$
Your WordPress should be visible at http://vccw.dev on your local browser.

For development within an IDE, the following options might be possible as a suggested starting point:

+ WinSCP (Windows) connecting straight to the VM
+ An SFTP plugin for Sublime Text
+ Notepad++ has built in FTP plugin that does support SFTP
+ Do your development in vim over terminal SSH'ed :dancer: 

