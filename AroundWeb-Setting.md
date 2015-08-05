# Setting Around Web App to local.


## Install dependancies for development with NodeJS.

### NodeJS
    $ # Mac version
    $ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    $ brew install nodejs
#### Check node version and npm (node package manager) version:
    $ node -v
    $ # => v0.10.30
    $ npm -v
    $ # => 2.0.0-alpha-5

### ExpressJS
    $ npm install -g express
#### Check version:
    $ express -V
    $ # => 4.9.0

### Testing tools
    $ npm install -g karma protractor
#### Check version:
    $ karma --version
    $ # => Karma version: 0.12.32
    $ protractor --version
    $ # => Version 2.1.0

### Bower
    $ npm install -g bower


## Clone project and install dependancies for this project.
    $ git clone git@github.com:kstreee-around/AroundWeb.git
    $ cd AroundWeb
    $ npm install


## Run server!
If you want to reload NodeJS server automatically when any files are changed, you need [nodemon](https://github.com/remy/nodemon).

    $ npm install -g nodemon

### Start nodemon

    $ nodemon ./bin/www
or

    $ npm run startnodemon


## Appendix

### Test
    $ npm run pretest
    $ npm run test-single-run
    $ npm run preupdate-webdriver
    $ npm run preprotractor
    $ sh ./scripts/selenium.sh install # because of bug when installing selenium: https://github.com/angular/protractor/issues/1005
    $ npm start # start server
    $ # webdriver-manager start # start selenium server
    $ npm run protractor

