# Developing building-blocks locally

## Install Dependencies
Building blocks depends on [MongoDB](https://www.mongodb.org) and [Redis](http://redis.io) for storing user profiles and sessions (everything else is stored in [gists](http://gist.github.com))

#### OS X
```bash
brew install mongodb
brew install redis
# run the database servers in their own tabs
mongod --config /usr/local/etc/mongod.conf
redis-server /usr/local/etc/redis.conf
```

#### Ubuntu
```bash
sudo apt-get install mongodb redis
# run the database servers in their own tabs
mongod
redis-server
```

#### Other
Refer to [Redis Quick Start](http://redis.io/topics/quickstart) to set up a Redis instance.  
Refer to [Install MongoDB](http://docs.mongodb.org/manual/installation/) to set up a MongoDB instance for your platform

## Setup the project

```bash
git clone https://github.com/enjalot/building-blocks.git
cd building-blocks/
npm install
# building-blocks expects something in the secrets.json file, so the last step is: (to place replace this with your credentials, see Registering Github Credentials below)
cp secrets.json-example secrets.json
```

## Running the server

#### Pack the client-side assets
```bash
npm run local 
```
This command runs webpack to build the js & css bundles. This process watches for any changes to any client-side files and repacks them during development so there might not be any apparent progress in the terminal. It is customary to leave this running in its own tab during development.

#### Run the server
```bash
node server.js
```
You can use nodemon or node-dev to have the server restart when `server.js` is edited

#### Test it out!
Then take any bl.ock and replace the bl.ocks.org part with localhost:8889 like
[http://localhost:8889/syntagmatic/0d4f736796ab7b465020](http://localhost:8889/syntagmatic/0d4f736796ab7b465020)

## Registering Github Credentials

If you'd like to enable GitHub authentication (for saving and forking as a logged in user) you will need to:

1. [Register a GitHub application](https://github.com/settings/developers)
2. Fill secrets.json with the client ID and secret key from GitHub