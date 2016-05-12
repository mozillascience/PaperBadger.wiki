# The Migration
As specified in issue [#159](https://github.com/mozillascience/PaperBadger/issues/159), badgdekit hasn't been very stable and it is not being actively developed anymore, so a new badges issuing/earning service is needed.

> WIP: Please note this is a work in progress, only started in May 2016.

This is a bit of a brain dump to start organising the work to be done. As this is being written and number of potential tasks will be highlighted as `> Task: Description`, and after discussion, they will be added to the issues list (with a tag similar to *badgr_migration*.

## Badgr-server
Badgr-server is the code behind [Badgr.io](badgr.io) and it is open source.

## Other potential solutions
We also looked at _Credly_. Nice docs and support, but it is a commercial service only (nothing bad with that), and there's no way to host your own server, so development has to be done against their server.


# The Migration Roadmap
More stuff here. _WIP_

## Running your own badger-server
Install, Admin, Development tricks. _WIP_

### Installation
The installation instructions for badgr-server are not very complete. You can try and install it manually on your machine by following their [readme](https://github.com/concentricsky/badgr-server).

If you use Docker, the [local-badgr-server](https://github.com/josmas/local-badgr-server) project provides a Dockerfile and instructions on how to build an image and use it, based on Ubuntu 14.04.

It should be easy to create a bash script for linux/mac based systems (pull requests welcome, and help much appreciated) from the instructions in that [Dockerfile](https://github.com/josmas/local-badgr-server/blob/master/Dockerfile), probably making use of _virtualenv_ (as explained in the current script) if the server will be installed with other software.

> Task: Create install script if needed.

> Task: Install test server or prod server instead of the current badgekit service (automate this). Figure out testing setup as described in [#75](https://github.com/mozillascience/PaperBadger/issues/75).

## API modules
Developing nodejs modules to wrap the badgr APIs. It may be just one module, or may be useful to split functionality in something like badgr-auth, badgr-issuer, badgr-earner, maybe some baking functionality as a module too (TBD). _WIP_

> Task: create nodejs module(s)