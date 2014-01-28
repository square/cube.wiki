# THIS PAGE IS A WORK IN PROGRESS

## Setup dev machine

> Tested on Mac OSX 10.9

* Create Heroku account
* Install Heroku toolbelt https://toolbelt.heroku.com/

## Install on Heroku

__Via Your Terminal__

```bash
$ git clone https://github.com/square/cube.git
$ cd cube
$ rm .gitignore
$ heroku login
$ heroku create
$ heroku addons:add mongolab
$ echo 'web: node bin/collector.js' > Procfile
$ echo 'web: node bin/evaluator.js' >> Procfile
```

edit your bin/collector-config.js and bin/evaluator-config.js config files

```bash
$ npm install
$ git add . -A
$ git commit -am "init"
$ git push heroku master
$ heroku open
```