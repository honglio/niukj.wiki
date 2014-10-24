Often you will need to switch between branches, either because you are working on two branches/features at a time, or you need to review a colleague's branch. Here are the steps:

1. Check if you need to commit any changes to your current branch first, and do that if necessary.
2. Change to the new branch using your git client.
3. Ensure you have sync'd/pulled the latest version of that new branch from the GitHub remote.
4. Run `vagrant provision` from your host machine if you find problems (May not be needed in every case)

Usually, step 4 above is not necessary. `vagrant provision` takes a little time as it will clean working directories, ensure software is installed, install and build components, and update the database if necessary.

Additionally, usually you _don't_ have to restart the node.js process manually because the "supervisor" process will detect any changes to lib/server and restart if necessary every time. 

If a branch is using new or changed environment variables, then you need to kill the node.js process (ctrl-c), run `env-reload` and then `make` again. Or it's recommended you run `klsg` instead as it combines `env-reload` and `make`. If you don't do this then node won't detect the change in environment settings.