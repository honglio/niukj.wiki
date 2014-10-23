### Overview
Vagrant is used to provide a consistent and repeatable development environment for everyone contributing to the git source code. All development and testing must be done within Vagrant as per the below description. The only commands to run on your host start with `vagrant` - everything else should be run from the Vagrant prompt.

### Installing Vagrant
#### Windows

1. You need to install [VirtualBox](https://www.virtualbox.org/), [Vagrant](http://www.vagrantup.com) and [GitHub for Windows](https://windows.github.com/). You will also need to have an SSH command-line client, such as from Cygwin or Msysgit or http://sshwindows.sourceforge.net/. Make sure that when you type "ssh" from the command line, that it's working.
2. Clone the repository (github.com/rarkins/keylocationsg) using the GitHub client
3. Make sure you're on the `develop` branch
4. In GitHub for Windows, click on the top right "tools and settings" then "Open a shell here"
5. In the shell, modify properties of the window so it keeps a really long buffer. I set my width to 120 and buffer height to 9999. I forget if you need to modify the other ones to match the 120 width or if it automatically follows.

**_NOTE: To access the buffer properties. You need to click on the layout tab. Refer to the image below._**
![](https://www.evernote.com/shard/s180/sh/b6b1fd30-30aa-44da-83e0-f98cb656a455/ffb18bcb86769ba4d452c436d502456a/res/7b81272c-379e-4af9-9804-ad49da5359a0/skitch.png?resizeSmall&width=832)

#### Mac OS X or Linux

1. You need to install VirtualBox and Vagrant, and GitHub is best to start with if you're using a Mac.
2. Clone the repository
3. Check you're on `develop` branch
4. Open a shell to the project directory and proceed

### Installing the vagrant-cachier plugin

This step is optional, but recommended. After you have installed Vagrant, run `vagrant plugin install vagrant-cachier` from the command prompt. This will install a plugin which should help speed up `vagrant up` in future by caching installation packages locally.

### Starting Vagrant

1. Run ```vagrant up``` to bring up a Vagrant VM with the project provisioned.
2. Run ```vagrant ssh``` to connect to the Vagrant VM. 
3. Run ```klsg``` to start the node.js process.

### Overview

- Once you've run `vagrant up`, it has booted up a Linux (Ubuntu) virtual machine using VirtualBox
- The Ubuntu VM is created/customised for the project (e.g. preinstalled with postgresql) but also has some run-time customisation too (e.g. install the latest node dependencies, based on what's in the source code, because these can change all the time and shouldn't be preinstalled)
- The project directory (i.e. keylocationsg, cloned from GitHub) is mapped by a type of file sharing between your PC and /vagrant on the VM. So any change you make on your PC (e.g. with your code editor of choice) is automatically also the same inside /vagrant. Hence any changes you make should be automatically seen in the website running on your VM
- If you make a change to lib/server, the node process will detect that, and restart itself (takes a few seconds) and refresh the page. 
- If you make changes to lib/client, this will be detected and any changed bundles will be "rebuilt" into public/
- So if you change branches, create branches, swap branches, merge them, etc.. what you are effectively doing is changing files located inside keylocationsg and hence /vagrant. They will be detected immediately and reflected in the browser
- Always check how your changes look on localhost:3000 before sync'ing them to GitHub and submitting a Pull Request.

### Using Vagrant

#### Source Code Editing/IDE
The project directory is intelligently shared by Vagrant between the host computer (i.e. the developer's PC or laptop) and the guest virtual machine. Therefore you can use your preferred IDE (such as JetBrains WebStorm) to edit files on your host computer and have them served immediately by the node.js process running inside the guest VM from `/vagrant`.

#### Port Forwarding
Port forwarding is set up from the guest VM to the host computer. The following ports are forwarded:
* 3000 = > 3000: This allows browsers on the host computer to open http://localhost:3000 and see the site being served by node.js running inside the guest VM
* 5432 => 5432: This allows PostgreSQL tools on the host computer to connect to PostgreSQL on the guest VM. 
* 35729 => 35729: This allows for LiveReload to work on browsers running on the host computer.

These ports can be changed by creating and editing the config/local/env.local file. For further details on changing your environment, you can later read [[Configuration and Environment|Configuration and Environment]]

#### Software and settings
All software and settings should be either installed via Vagrant (e.g. Vagrantfile) or checked into the repository as part of the Vagrantfile, or other settings files which Vagrant then uses during provisioning. This is so that the environment is equivalent on all develop systems, but also so that if you reload the Vagrant environment yourself then all settings are restored and not lost.

### Suspending, resuming and reloading Vagrant

#### Suspending and resuming
If you wish to keep Vagrant running at all times, this is fine. If you wish to suspend it but save system state, use ```vagrant suspend```. Then, ```vagrant up``` will resume from where you left off, instead of bringing up a new VM.

#### Reloading
If changes to the environment require a refresh to Vagrant, then you can run ```vagrant reload --provision```.

#### Restarting
If you need to delete the current VM and start over, then execute ```vagrant destroy``` to delete the existing VM. After that ```vagrant up``` can be used again to bring up a fresh VM.

### Sharing Vagrant Machine

#### Overview
Sharing a vagrant machine allow other people to use your vagrant machine remotely, mostly to view web to view local vagrant web pages from another PC/mobile device.

#### Creating a vagrant could account
To share a vagrant instance you need a vagrant cloud account, it's free and you need to do it only once
simply visit https://vagrantcloud.com/account/new and create an account.

#### Linking your vagrant 
To link your vagrant cloud account to your vagrant machine, simply run
```sh
vagrant login
```
and enter your username and password
you only need to do this once

#### Sharing your machine
After creating a vagrant cloud account and linking it to your vagrant machine
to share a vagrant machine simply run
```sh
vagrant share --http 3000
```
`3000` being your node port, if you has changed it change `3000` to whatever your port is.
the sharing URL will show up on the console, if you are having a hard time finding/copying it, visit https://vagrantcloud.com/shares , it will show all vagrant instances currently being shared with an URL to them.
#### Stop Sharing
The `vagrant share` command will keep running as long as your instance shared, killing it (^+C) will stop the sharing process.