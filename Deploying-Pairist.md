Pairist is a simple Firebase app. This means it is easy for your team/organization to deploy their own Pairist! 

Follow the steps below to learn how. It should only take about 10 minutes.

# How to deploy

1. **Set up a Firebase project for your Pairist instance.**

    - Go to the [Firebase console](https://console.firebase.google.com/u/0/) and add a new project.
    - From the console, create a new Realtime Database for your project. You can leave it in "Locked" mode.
    - Find the authentication page, click "Get started", and enable the "Email/Password" sign-in method.
    - Find the billing page and upgrade your project to the **"Blaze - pay as you go"** plan.
    - Under project settings, set a "Public-facing name" for your project (e.g. "MyOrg's Pairist").
    - From the project settings > service accounts tab, generate a new service account key and save the JSON file somewhere secure. You will need this for deploying!

1. **Clone the Pairist repo.**

    - `git clone https://github.com/pivotal-cf/pairist.git ~/workspace/pairist`

1. **Install dependencies.**

    - Install Node/npm, if you don't already have them. There are lots of ways to do this, but some options are listed [here](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).
    - Install Yarn, as described [here](https://classic.yarnpkg.com/en/docs/install/).

1. **Install the Firebase CLI & target new Firebase project.**

   - Can either install with NPM (`npm install -g firebase-tools`) or as a standalone binary (`curl -sL firebase.tools | bash`). More options are listed [here](https://firebase.google.com/docs/cli).
   - Run `firebase login` (which will pop up a browser window to authenticate).
   - Run `firebase projects:list` to list your projects (which should include the one you created earlier).
   - Run `firebase use <your-project-id>` to target your new project.

1. **Run the deploy script.**

   - Run `yarn deploy` from the repo directory with the following environment variables set:
        - `PAIRIST_PROJECT_ID`: this is your project ID (the one you used for `firebase use <your-project-id>`)
        - `PAIRIST_SERVICE_ACCOUNT_PATH`: path to service account key JSON file for your project
        - `PAIRIST_FIREBASE_API_KEY`: can be found in the Firebase console, under project settings

# Troubleshooting

- **Problem:** You get an error when deploying like: `Error: HTTP Error: 400, Billing account for project '___' is not found. Billing must be enabled for activation of service(s) 'cloudbuild.googleapis.com,containerregistry.googleapis.com' to proceed.`
    - **Solution:** In the Firebase console, make sure your project is set to the "Blaze - pay as you go" plan, not the free plan. 