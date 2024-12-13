# Prerequisites

There are some mandatory software to be able to run the project, without all these software the project will be unable to be ran, maintained, and further developed.

+ VsCode is optional, you can use other tools such as Vim, but VsCode is an open-source code editor that allows developers to write and work on code easily, works well with GitHub and has many extensions that can boost code production. You can download VsCode on the official website: https://code.visualstudio.com/download
+ Node.js and Node Package Manager which are typically installed together. You can download Node on the official website https://nodejs.org/en
+ Git for Github operations. You can download Git on the official website: https://git-scm.com/downloads
+ Google Cloud SDK for cloud deployment. You can download the SDK on the official website: https://cloud.google.com/sdk/docs/install
+ A computer that has access to the internet and at least 1GB of space after installation of software.

Ensure all the required software are installed in their desired/default locations unless you are capable to managing them directly.

# Step-by-step instructions for setting up the project.
Before anything, you need to know how to set up your system environment variable paths. This ensures your computer knows where to get the contents of the installation. This must be done for your respective operating system. On windows this can be done as follows:

+ In your windows search, look up ```Edit the system environment variables```

![image](https://github.com/user-attachments/assets/01407aeb-bb50-4843-9f24-e56102827a86)
![image](https://github.com/user-attachments/assets/b935a472-64c6-4ab9-bc18-489fe554b581)

+ Next in the Advanced settings tab, click on the Environmental Variables option.

![image](https://github.com/user-attachments/assets/837dbf2f-c2fb-473a-843b-882946ea6d75)

+ On the System Variables click on Path, and then edit.

![image](https://github.com/user-attachments/assets/de7b6bf0-500b-4bb7-acfb-a939a1ff878f)

+ Create a new path to the root directory where the software lives.

After downloading the prerequisite software and the setup of the system variables, you can host a default domain inside google cloud since that is where our project is hosted.

It's a rather easy process, even without a custom domain google will still allow you to host your project and access it through its cloud services. It will be in the form of ```https://<project-id>.<region>.r.appspot.com```. First make an account for yourself in the Google Cloud Console. Then create a new project so you would be able to deploy onto it when the time comes. Further steps for google cloud will be shown below.

- Using either VsCode or another text editor, clone the existing public GitHub repository
  - Go to the original GitHub repository and make sure to copy the HTTPS code: https://github.com/lpep64/Blockchain-Ticketing.git.
  - Navigate to a desired directory that will house the code inside the repository.
  - For example if you wish to have the project directly on your desktop:
  ```
  cd C:\Users\User\OneDrive\Desktop\
  git init
  git clone https://github.com/lpep64/Blockchain-Ticketing.git
  ```
- Install dependencies on the correct path
  - Go to the project's root directory by running command in terminal:
  ```
  cd Blockchain-Ticketing
  ```
  - Install the dependencies and packages inside the root and vue-app directory. This is also a great time to initialize your Google Cloud instance. It will create a default domain for you on the google cloud since we already have the project id's, region and appspot already configured.
  ```
  npm install
  cd vue-app
  npm install
  cd ..
  gcloud init
  ```
- Build the project for production and starting the project locally for viewing and development
  - Go into the vue-app directory since that is where the app mainframe resides and build the project
  ```
  cd vue-app
  npm run build
  ```
  - Next back out into the root directory and start the project
  ```
  cd ..
  npm run start
  ```
  - The project should be running now on the localhost:8080. Check it yourself by entering localhost:8080 in your default browser

- Google App Engine Deployment to Cloud
  - Finally once the project looks good to you, stop the instance running by doing the command ```Ctrl + c``` in the terminal
  - Deploy the application with the command
  ```
  gcloud app deploy
  ```