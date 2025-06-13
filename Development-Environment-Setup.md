This page describes the development tools you need and the steps for setting them up to start contributing to the Creative Computing Cookbook project. 

## Installation

1. Install [Node.js](https://nodejs.org/en/download). v22 (LTS as of writing) works. **You should NOT use "current"! And you absolutely should NOT use odd-numbered versions under any circumstances!!!** It doesn't matter how you install it. If you have v18 or v20 they'll also work, you do not have to upgrade.
2. Clone the repository and open terminal in the resulting project directory.
3. `npm i`
4. `npx @11ty/eleventy --serve` to build the pages and run a local server to serve the pages.

## Google Firestore setup

This is for the `dynamic` branch.

1. If you started with the `main` branch, you will need to `npm i` again only on the first time you switch to the `dynamic` branch.
2. Download the authentication file from the Slack chat (it is in a DM). **Do not upload it to the repository!!!** These credentials only allow you to read the database, not modify it.
3. Define `GOOGLE_APPLICATION_CREDENTIALS` environment variable to be the absolute path to the above file. See [here](https://cloud.google.com/firestore/native/docs/create-database-server-client-library#set_up_authentication).
4. `npx @11ty/eleventy --serve`