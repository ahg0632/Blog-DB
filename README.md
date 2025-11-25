# Blog Launcher Page w/ DB

A blog website launcher page with a mongo db database. This project will not run unless an established connection is made with mongodb. Additionally this project uses mongoose as a wrapper for mongodb to use schemas for blogs.

**Warning:** This project takes a bit more debugging if attempting to use as you will need to setup your own mongodb which will involve debugging as changes in mongodb may affect this project. The purpose of this project was to learn to use databases therefore this project will not be updated. **Attempt to run at own risk.**

## Setup

**Requirements:**

- Node.js
- npm
- MongoDB
- Mongoose npm
- IDE of choice (Vscode used)

### Installation

Follow documentation to install Node.js and npm in the link provided:
[Node.js/npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm#using-a-node-version-manager-to-install-nodejs-and-npm)

Follow documentation to install mongodb in the link provided and navigate to docs when needed:
[mongodb](https://www.mongodb.com/)

### Run

Check installation of Node.js and npm

```bash
node -v
npm -v
```

Ensure terminal is in the same directory as the project otherwise `cd` into `blog-with-database`

```bash
cd ~/blog-with-database
```

or drag and drop folder

```bash
cd <drop folder>
```

Follow documentation to establish connection and some adjustment on the code might be necessary:

```bash
npm install mongodb
```

Run the following if `package-lock.json` file exists:

```bash
npm ci
```

No lock file:

```bash
npm install
```

To start the program type the following commmand:

```bash
npm start
```

Go to `localhost:3000` on a browser

### How to use

Ensure connection has been established and a cluster is made for the database. In the database cluster a schema needs to be added to reflect the blog post schema. Once a post is made it should appear in the database.

The website runs locally on `localhost:3000` and only displays the landing page with a boilerplate post using Lorem Ipsum.

To write a blogpost go to `localhost:3000/compose` and fill in the form then click `Upload`.
The blog will appear on the front page and will remain there until the program is terminated. Posts can continue to be made and they will appear shortened to avoid clogging screen real-estate.

### Terminate Program

- Go to terminal
- Ensure terminal is in the same directory as the root of the project `blog-with-database`
- Focus terminal by clicking somewhere on the blank screen of terminal
- Using keyboard press the following keys `Ctrl+c`
- Program should terminate and port `3000` will be closed
- Close connetion on database
- Shut down instance on database

Other:
Whichever IDE is being used locate a **Stop** button to stop the program as an alternative
