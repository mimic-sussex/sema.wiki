This page provides a step-by-step tutorial on how to setup Sema on your own server. 

### Pre-requisites
Things that you need to have installed in your server. 

* Yarn 

* Node version 14.4.0 LTS

* Apache Web Server 

* Routify configuration for Apache: https://routify.dev/examples/apache-config

* Node application monitor: nodemon

### Walkthrough 

Access your server via ssh and authenticate 

`$ ssh your-server-url`

Go to your apache web space directory   

/var/www/

and `git clone` sema's github repository into that directory

`$ git clone https://github.com/mimic-sussex/sema.git`

Next, you need to build sema using `yarn` so that it generates the deployment folder





