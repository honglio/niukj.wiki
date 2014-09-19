Here's a list of grunt commands:
### run
Runs the web app in development mode, using `nodemon` to detect changes to `server` and restarts the app.
### run-production
Runs the web app in production mode.
### clean-public
Deletes the public directory.
### clean-node
Deletes the node_modules directory
### clean
Runs `clean-public` then uses `git clean` to remove all untracked files except node_modules.
### clean-all
Runs `clean` plus `clean-public`. i.e. removes almost everything.
### npm
Runs `npm install`
### npm-production
Runs `npm install --production`
### build
Performs npm and component installs, then seeds the database. Used for development mode.
### build-production
Performs npm production install then build for production.
### test
Runs all mocha test scripts.
### deploy-staging
Deploys current branch to AWS-Staging.
### deploying-production
Deploys current branch to AWS-Production.
### seed
Recreates the database tables and provisions them.
### d3
Builds the d3.js file.