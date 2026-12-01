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

## 6. Update Firestore and Storage Security Rules

This project uses Firebase Firestore and Storage with security rules for production use.
The rules are managed locally and deployed to Firebase using the Firebase CLI.

### Firestore Rules

1. After running `firebase init` and selecting Firestore, the `firestore.rules` file is generated.
2. Open `firestore.rules` and replace the default rules with:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /users/{userId} {
      // Anyone signed in can read, but only the owner can write
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == userId;
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

3. Deploy the Firestore rules:

```bash
firebase deploy --only firestore:rules
```

### Storage Rules

1. After running `firebase init` and selecting Storage, the `storage.rules` file is generated.
2. Open `storage.rules` and replace the default rules with:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {

    // Match files in the "uploads" folder, named with the user's UID
    match /uploads/{userId}/{allPaths=**} {
      // Only allow the user who owns the folder to read/write
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    // Deny all other access
    match /{allPaths=**} {
      allow read, write: if false;
    }
  }
}
```

3. Deploy the Storage rules:

```bash
firebase deploy --only storage
```

### Deploy Both Rules

Alternatively, to deploy both Firestore and Storage rules at the same time, run:

```bash
firebase deploy --only firestore:rules,storage
```

This updates the rules in the Firebase Console to match the local rule files.

After making changes to either rule file, run the appropriate deployment command again.

### Important Notes

- Make sure users are authenticated (Google Sign-In must be enabled for this app).
- Files must be uploaded to the correct path: `uploads/{user.uid}/{fileName}`.
- Firestore documents must follow the path: `users/{user.uid}`.
- All authenticated users can read user documents in Firestore, but only the document owner can write to their own document.
- Users can only read and write files in their own Storage folder.

## 7. Push Changes to GitHub

Run the following commands:

```bash
git add .
git commit -m "Configure Firebase project"
git push origin main
```

GitHub Actions will automatically build and deploy the React application to Firebase Hosting if the deployment workflow is configured successfully.
