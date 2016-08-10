## Why though?
A local development environment is recommended when developing for TYNT's WordPress because:
- You can develop offline/no internet
- Mistakes you might make during dev won't affect anyone
- We've set up a continuous integration and deployment capability
- You get the speed and practicality of developing from your own machine

This provides clear benefits compared to developing over a remote SSH link (requires internet and firewall circumvention) or heaven forbid, developing on the live website. 

The rest of this guide explains how to setup your local WordPress dev environment, checking out the TYNT WordPress theme, and our Git collab development conventions.

## Installing VCCW for WordPress dev
[VCCW](http://vccw.cc/) is a Vagrant-based WordPress development solution that's neatly packaged for us. Awesome!

Following the "Getting Started" instructions is pretty clear and straightforward.

> *Note*: As of Aug 2016, a Vagrant 1.8.5 bug means that your install will hang. [Read this](https://github.com/vccw-team/vccw/issues/125) for a fix. Maybe by the time you read this, Vagrant 1.8.6 will have dealt with this.


