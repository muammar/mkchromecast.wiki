Below you will find some guidelines to contribute to the development of this application. To start, the structure of the git repository is as follows:

* `master` branch is used to deliver stable releases. 
* `devel` branch is used to active development. 
* `debian` branch is used to everything related to debian packaging. Normally, this branch will be up to date with respect to `master`, but this may change later. 
* `gh-pages` branch contains all files needed by the http://mkchromecast.com website. 
* `pyinstaller` was used for create a macOS app, but this will be not used anymore. 

Then, for fixing bugs related to stable releases, the development should be done either directly on `master` or merged from another branch (this one can be named as you like). 
