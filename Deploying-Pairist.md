**NOTE: These instructions are still a WIP! They will be fleshed out soon.**

Pairist is a simple Firebase app. This means it is easy for your team/organization to deploy their own Pairist! 

Follow the steps below to learn how. It should only take about 10 minutes.

# How to deploy

1. **Make a Firebase project for your Pairist instance.** This will contain all resource and allow admin access.

    - Go to the [Firebase console](https://console.firebase.google.com/u/0/) and add a new project.
    - From the console, create a new Realtime Database for your project. You can leave it in "Locked" mode.

1. **Clone the Pairist repo.**

    - `git clone https://github.com/pivotal-cf/pairist.git ~/workspace/pairist`

1. **Install dependencies.**

    - Install Node/npm, if you don't already have them. There are lots of ways to do this, but some options are listed [here](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).
    - Install Yarn, as described [here](https://classic.yarnpkg.com/en/docs/install/).
    - Use Yarn to install project dependencies: `cd ~/workspace/pairist && yarn`

1. **Install the Firebase CLI & target new Firebase project.**

   - Can either install with NPM (`npm install -g firebase-tools`) or as a standalone binary (`curl -sL firebase.tools | bash`). More options are listed [here](https://firebase.google.com/docs/cli).
   - Run `firebase login` (which will pop up a browser window to authenticate).
   - Run `firebase projects:list` to list your projects (which should include the one you created earlier).
   - Run `firebase use <your-project-id>` to target your new project.

1. **Run the deploy script.**