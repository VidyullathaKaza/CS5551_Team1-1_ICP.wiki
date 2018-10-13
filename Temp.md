Name:      **Vidyullatha Lakshmi Kaza**

Class ID:  **26**

Email ID:  **vkrwc@mail.umkc.edu**

# PART-1

## Login and Registration Activity

**The main aim of the application is to have a SignUp and Login activity by using the cloud services like Firebase for the Real Time storage. Firebase is a cloud service provider.**

### Steps for adding Firebase to our project

Firebase.google.com -> New Project -> Firebase Panel -> Android Icon 

We can get the package name from AndroidManifest.xml file. Copy the package name and paste it here and then click on Add App.

When we click Add App, a file named google-services.json will be downloaded. We need to paste this file inside app directory of your project. 

Project level build.gradle file and modify it as follows.

Pic

App level build.gradle file is as follows.

Pic

Now sync your project with Gradle.

## Adding Firebase Authentication

We are building a user registration application, we need to add Firebase Authentication to our project. For this go inside app level build.gradle file and inside dependencies block add the following line.

dependencies {

    compile fileTree(dir: 'libs', include: ['*.jar'])

    testCompile 'junit:junit:4.12'

    compile 'com.android.support:appcompat-v7:24.0.0'
 
    //add this line

    compile 'com.google.firebase:firebase-auth:9.2.1'
}

## Enabling Email/Password Authentication
Firebase panel -> Develop -> Auth
 
Set Up Sign In Method -> Email/Password ->Enable -> Save.

## Creating User Signup Form
Now we will create a form in our activity from where user can Sign Up to our app.

activity_main.xml code. Pic

Activity_main.xml pic

The above code will generate the following UI.
 
_Pic_

## Understanding Firebase Signup
This is the main part of our Android Firebase project. 
### Step #1
First we will define a FirebaseAuth object. Then inside method onCreate() we will initialize this object. See the following code snippet.

Pic

### Step #2
Now we will call the method createUserWithEmailAndPassword() from the FirebaseAuth object. This method take two String parameters for email and password. And we attach a OnCompleteListener on it to check the task is completed or not.

Pic

## Implementing Firebase Signup
The following code in your MainActivity.java

MainActivity.java Pic

Add internet permission to your AndroidManifest.xml file.

AndroidManifest.xml Pic

Now run the application. 

Click on Signup and if you got the success message. Check your firebase console.
 
Pic


## Home Activity





