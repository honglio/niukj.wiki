### Structure Overview

```
├── bin                                          
│   ├── postgres                               # PostgreSQL provisioning
│   ├── scripts                                # Executable scripts
│   └── thumbnails                             # Condo thumbnails (dev condos only)
├── config                                          
│   ├── environments                           # One per environment
│   ├── local                                  # Local overrides
│   ├── vars                                   # Data for config loader script
│   └── index.js                               # Config loader script
├── grunt                                      # Auto-loaded grunt scripts
├── lib                                          
│   ├── client                                 # Client side includes
│   └── server                                 # Server side includes
├── pages                                          
│   ├── blog                                   # Markdown blog pages for /blog/
│   └── guide                                  # Markdown guide pages for /guide/
├── public                                     # Dynamically generated from lib/client. Never edit public files directly.
├── test                                       
│   ├── client                                 # Client unit tests
│   ├── functional-intern                      # Intern functional tests. To replace CasperJS functional tests
│   ├── functional                             # CasperJS functional tests. To be deprecated by theintern
│   └── server                                 # Server unit tests
│
├── Gruntfile.js                                 # Grunt config
├── Makefile                                     # Make config
├── Vagrantfile                                  # Vagrant config
├── component.json                               # Configuration for component package manager
└── package.json                                 # Npm config
```

###  Structure Details

#### Config files

```vagrant up``` will read in ```Vagrantfile``` and then do the following:

- Start virtual machine (Ubuntu 12.04.4 plus add-ons)
- Call `bin/scripts/vagrant-provision.sh` for application and data provisioning

Config files are all located under `config/`

#### bin/

This includes any binaries or executables.

#### lib/

Lib contains the core project that's splint into `server` and `client`.

#### lib/server

This houses all 'server' related apps. The route file, `lib/server/index.js`, mounts all the app directories. 


#### lib/client

Similary, the this directory contains client side apps that are built to the public folder. Currently, we are reusing the bower components but these will be replaced by smaller ones. The bootstrap component will however remain in the gloabl component.

#### test/

These exist inside ``test/```. The client side tests will be refactored to use mocha unless otherwise. `mocha-phantomjs` will be used to run server and client tests once. For new tests please use `mocha` and `sinonjs`. Also, please contribute to this [wiki](https://github.com/rarkins/keylocationsg/issues/193) especially if you are in favor of jasmine and karma.

