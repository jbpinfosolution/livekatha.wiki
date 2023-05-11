Welcome to the livekatha wiki!

# Frontend
React -18.2.0,
node -16.17.0,
ionic -v6,
# Third-party library
ionicons -6.0.3,
axios -1.1.3,
react-player -2.11.0
# Backend
node -16.17.0,
express -4.18.2,
cors -2.8.5,
mongoose-6.7.2
# Database
mongodb atlas
# Deployment of backend server
deployment platform-https://www.cyclic.sh/
1. First of all, create a build of the frontend using "npm run build".
2. Copy the build folder and paste it into the backend directory. If the build folder already exists, delete the old one and paste the new build folder.
3. Push the backend code to GitHub.
4. Log in to cyclic.sh with your GitHub account.
5. After logging in, you will be redirected to the dashboard page, where you will see two options:
 i. Create a new app with the "Deploy Now" button.
 ii. Already deployed apps section.
6. If you want to deploy a new project, click on the "Deploy Now" button.
7. You will then be redirected to the project select page, where you will see two options: "Starter Templates" and "Link Your Own."
8. Click on "Link Your Own" and select your project repository and connect it to GitHub. Then, the project deployment will start, and after completion, you will get the live URL of your project.
9. If your project is already deployed, then you don't need to redeploy it. It will automatically redeploy when you push new changes to the GitHub repo.
# Apk build steps
requried tools-
**Android Studio Dolphin | 2021.3.1 Patch 1**,
**Java Development Kit (JDK): 19.0.1**
1. First of all, create an Android build using "ionic capacitor build android".
2. Then, Android Studio will automatically open and project sync will start.
3. After sync completion, select the "Build" option from the top menu and then select "Build Bundle(s) / APK(s)" and choose "APK".
4. Once the APK is built, you can find its location by clicking on the "Locate" button.
# Abb build steps
1. The first two steps are the same for building an APK.
2. After sync completion, select "Generate Signed Bundle / APK" from the top menu.
3. Then, open a new menu and click the "Next" button with "Android App Bundle."
4. You will see some input fields. In the "Keystore path" section, select your project's .jks file by "choose Existing." In the "Keystore password" section, enter "Welcome@1." In the "Key alias" section, choose the key file. In the "Key password" section, enter "welcome@1" as the password. Then, click on the "Next" button.
5. Select the release option and click on the "Finish" button.
6. Once the ABB file is built, you can find its location by clicking on the "Locate" button.
# Important points
1.During development, use AdMob test IDs and set isTesting=true to avoid violating the terms and conditions of AdMob.
