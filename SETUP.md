# React Firebase Project Setup Guide

## 1. Create a GitHub Repository

On GitHub, click **Use this template → Create a new repository**.

## 2. Clone the Repository

Use `git clone` to clone the repository to your local machine.

```bash
git clone <repository-url>
```

Navigate to your project directory.

## 3. Configure Firebase

1. Open the [Firebase Console](https://console.firebase.google.com/).
2. Create or select a Firebase project.
3. Go to **Add Your App → Web App**.
4. Copy the Firebase configuration and replace it in `firebase.js`.
5. Enable **Authentication, Firestore, Storage, and Hosting**.
6. For Firestore and Storage, start in **Production mode**.

## 4. Install Firebase

From the command line, run the following command in your working directory to add the Firebase JavaScript SDK to your React project:

```bash
npm install firebase
```

If you have not already installed the Firebase CLI and logged in, run:

```bash
npm install -g firebase-tools
firebase login
```

## 5. Initialize Firebase

Run:

```bash
firebase init
```

Follow the prompts below:

### Firebase Features

- **Are you ready to proceed?** Yes
- **Which Firebase features do you want to set up for this directory?** Select Firestore, Storage, and Hosting using Space, then press Enter.

### Project Setup

- **Please select an option:** Use an existing project
- Select your Firebase project.

### Firestore Setup

- **What file should be used for Firestore Rules?** `firestore.rules`
- **What file should be used for Firestore indexes?** `firestore.indexes.json`

### Hosting Setup

- **What do you want to use as your public directory?** `build`
- **Configure as a single-page app (rewrite all URLs to /index.html)?** Yes
- **Set up automatic builds and deploys with GitHub?** Yes
- **For which GitHub repository would you like to set up a GitHub workflow?** Enter your repository in the format `user/repository`.
- **Set up the workflow to run a build script before every deploy?** Yes
- **What script should be run before every deploy?** `npm ci && npm run build`
- **Set up automatic deployment to your site's live channel when a PR is merged?** Yes
- **What is the name of the GitHub branch associated with your site's live channel?** `main`

### Storage Setup

- **What file should be used for Storage Rules?** `storage.rules`

## 6. Update Firestore and Storage Rules

Replace the Firestore and Storage rules in the local `firestore.rules` and `storage.rules` files with the rules provided in the README.

Then run the following commands to deploy the updated rules to Firebase:

```bash
firebase deploy --only firestore:rules
firebase deploy --only storage
```

This updates the rules in the Firebase Console to match the local rule files.

## 7. Push Changes to GitHub

Run the following commands:

```bash
git add .
git commit -m "Configure Firebase project"
git push origin main
```

GitHub Actions will automatically build and deploy the React application to Firebase Hosting if the deployment workflow is configured successfully.
