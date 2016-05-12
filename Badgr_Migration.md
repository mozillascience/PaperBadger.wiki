# The Migration
As specified in issue [#159](https://github.com/mozillascience/PaperBadger/issues/159), badgdekit hasn't been very stable and it is not being actively developed anymore, so a new badges issuing/earning service is needed.

> WIP: Please note this is a work in progress, only started in May 2016.

## Badgr-server
Badgr-server is the code behind [Badgr.io](badgr.io) and it is open source.

## Other potential solutions
We also looked at _Credly_. Nice docs and support, but it is a commercial service only (nothing bad with that), and there's no way to host your own server, so development has to be done against their server.


# The Migration Roadmap
More stuff here. _WIP_

## Running your own badger-server
Install, Admin, Development tricks. _WIP_

## API modules
Developing nodejs modules to wrap the badgr APIs. It may be just one module, or may be useful to split functionality in something like badgr-auth, badgr-issuer, badgr-earner, maybe some baking functionality as a module too (TBD). _WIP_