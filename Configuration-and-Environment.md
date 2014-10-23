### Theory
Settings for the application are defined individually rather than grouped into buckets. i.e. instead of having logic in the code such as ```if env==development, then enable livereload``` instead we control such settings individually such as ```if livereload==enabled, then enable livereload```.

The second major concept is that all configuration is retrieved from the environment. i.e. settings in scripts and applications should be defined by an equivalent environment variable.

To set up the environment variables, there are three tiers:

- Default settings: Default settings for the app, configured using `convict`.
- Environment settings: Settings per-environment (AWS production, AWS staging, Vagrant) which either override or supplement the default settings.
- Local settings: Per-developer settings, should only be used to override variables already found in default or environment settings.

### Practice

#### Configuration loader

`config/index.js` is the primary configuration loader for the project, and is also used by functions such as database seeding or test execution.

Any configuration variable which is used by javascript applications should be defined here first. Each variable is self describing, and requires a default value, so if there is no proper default then you should set it to be an empty string.

Variables are defined with a hierarchy, such as pg.host, pg.port, etc.

#### Environment files

##### config/environments/env.vagrant.sh

This file is in *nix "export" format and is used both by Vagrant provisioning, as well as by all processes within Vagrant once it is running.

An example of a variable which is used only by Vagrant itself: `export VAGRANT_BOX_NAME=thomas.140320`

An example of a variable which is used both by Vagrant as well as by node.js: `export PGPORT=5432`

An example of a variable which is used only by node.js: `export KLSG_LIVERELOAD=true`

In addition to comments and newlines being ignored, you can also include Linux commands to be executed within Vagrant by `.bash_profile` - i.e. every time you start a new shell session, such as `git` commands.

##### config/environments/env.local.sh

This file (you will need to create it - it never gets checked into the repository) is used to override any fields in env.vagrant.sh. It's recommended that you simply copy `env.local.sh.example` to `env.local.sh` and then edit it as you need (e.g. uncomment relevant lines, and set the values you wish).

##### config/environments/env.[production, staging].sh

These files are used only when deploying code to AWS. They can essentially be ignored by all developers, except if the developer is working on the deployment process itself.

##### config/environments/.ebextensions/aws-all

These files comply with the AWS file format for defining configuration options. Files in this directory will be included for all AWS environments, i.e. staging and production. Hence, if you need to define a few configuration variable which has the same value for staging and production, then you define it here in `20_environment.config`, following the existing format.

##### config/environments/.ebextensions/aws-[production, staging]

There is one directory for each AWS platform that is used, to define configuration settings which are different across each platform. Developers should particularly pay note to `21_environment.config`, which contains the environment variables for each platform. If a new environment variable is added which requires unique values for production and staging, then it should be added here.

### Example

Let's say that a new configuration option is required, such as to use custom Google Analytics per environment, here are the steps:

* Add a new entry to `config/vars/google_analytics.js` such as:
```
  ga_id: {
    doc: "Google Analytics ID",
    format: "*",
    default: "",
    env: "KLSG_GA_ID"
  }
```
* Add new logic to the code, such as:
```
if (conf.get('ga_id') !== '') {
  // Inset GA code here
}
```

To test this:
* First, verify that no GA code is being inserted locally (because ga.id is empty)
* Add a `KLSG_GA_ID` value (can be made up) to `env.local.sh`, restart the app with environmnet variables reloaded (type `klsg` to reload environment and start the app), then verify that GA_ID is being inserted locally. 
* Add values - or placeholders - to `config/environments/ebextensions/aws-production/21_environment.config` as well as the corresponding staging file.