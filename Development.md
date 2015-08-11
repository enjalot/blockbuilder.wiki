# Development
To setup the server locally, setup dependencies then setup the server.

## Dependencies
NodeJS, MongoDB, and Redis are required (for sessions and users) so make sure you install them before proceeding any further. If you would like to tweak the default parameters, you can do so my modifying `server.js`. 

### Setting up databases
Make sure you initialize both Redis and MongoDB before running. 

#### For OS X
```bash
brew install mongodb
brew install redis
```

#### To start the databases

To start the mongo database service, open a new terminal tab and run:
```bash
mongod --config /usr/local/etc/mongod.conf
```

To start the redis server, open a new terminal window and run:
```bash
redis-server
```

#### For other platforms

1. Refer to [Redis Quick Start](http://redis.io/topics/quickstart) to set up a Redis instance.
2. Refer to [Install MongoDB](http://docs.mongodb.org/manual/installation/) to set up a MongoDB instance for your platform

## Project Setup and Running Server
#### 1. Initial Setup
```bash
git clone https://github.com/enjalot/building-blocks.git
cd building-blocks/
npm install
```

#### 2. Building JS / CSS Files
Built files are not included in this repo. To build files, [webpack](http://webpack.github.io/) is used. 

To have a continually running watch script, use `npm run buildWatch`, which will leave a process running which will re-build the file. This command runs webpack to build the js & css bundles. This process watches for any changes to any client-side files and repacks them during development so there might not be any apparent progress in the terminal. It is customary to leave this running in its own tab during development.

```bash
npm run buildWatch
```

To build the files once, without watching for changes, run:
```bash
npm run build
```

#### 3. Copy secrets
Building-blocks expects something in the secrets.json file.
```bash
cp secrets.json-example secrets.json
```

#### 4. Running the server
This will use node to launch the server:
```bash
node server.js
```

Leave the server running, and now you can access [http://localhost:8889](http://localhost:8889).

Then take any bl.ock and replace the bl.ocks.org part with localhost:8889 like  
[http://localhost:8889/syntagmatic/0d4f736796ab7b465020](http://localhost:8889/syntagmatic/0d4f736796ab7b465020)  

## GitHub authentication
If you'd like to enable GitHub authentication (for saving and forking as a logged in user) you will need to: 

1. [Register a GitHub application](https://github.com/settings/developers)  
<img src="http://i.imgur.com/ZSA1fQb.png" width="400">
2. Fill `secrets.json` with the client ID and secret key from GitHub  