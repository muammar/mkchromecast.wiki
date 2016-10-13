Below you will find some guidelines to contribute to the development of this application. To start, the structure of the git repository is as follows:

* `master` branch is used for delivering stable releases. 
* `devel` branch is used for active development. 
* `debian` branch is used for everything related to debian packaging. Normally, this branch will be up to date with respect to `master`. 
* `gh-pages` branch contains all files needed by the http://mkchromecast.com website. 
* `pyinstaller` was used for create a macOS app, but this will not be used anymore. 

Then, for fixing bugs related to stable releases, the development should be done either directly on `master` or merged from another branch (this one can be named as you like). 

Very new features that can break `devel` should be developed in a different branch. Of course, this later branch has to be mergeable with `devel` always. 