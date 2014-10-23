### Overview

There are two [Amazon Web Services](http://aws.amazon.com) ("AWS") environments:

* klsg-production : Production environment, based on `master` branch. Referred to internally as our "AWS-Production". This is the production site https://keylocation.sg
* klsg-staging : Testing/staging environment, based on `develop` branch. Referred to internally as "AWS-Staging". Has the URL https://staging.keylocation.sg

### Architecture

The site is hosted with AWS's [Elastic Beanstalk](http://aws.amazon.com/elasticbeanstalk/) ("EB"). For AWS-Production, this currently consists of one [Elastic Load Balancer](http://aws.amazon.com/elasticloadbalancing/) ("ELB") plus a single [Elastic Cloud Compute](http://aws.amazon.com/ec2/) ("EC2") instance which hosts Apache and node.js. This load balanced architecture is prepared for later expansions such as redundant EC2 instances for reliability, as well as faster EC2 instances for increased capacity (currently on t2.micro instances are in use). The setup of the ELB and Apache is such that developers shouldn't have to be aware of their existence - they just work automatically. 

### Deploying to AWS

#### Access Control
AWS-Production is based off `master` branch, and code for that should be committed only by @rarkins. AWS-Staging is based off `develop` branch and although code can be committed to there to by any developer, it's recommended that the environment _should_ only be pushed to by @rarkins or @kayoub5 after a Pull Request.

#### Branches
AWS-Production should only ever be pushed to from the master branch. Correspondingly, the master branch should always be pushed to AWS-Production whenever it has changed. In other words, the code in master branch should always be immediately deployed to AWS-Production.

AWS-Staging is usually only pushed to from the develop branch, although it may also be useful to push from feature or release branches (ask @rarkins if you need to do this).
