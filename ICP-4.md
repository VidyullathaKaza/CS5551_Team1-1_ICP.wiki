Name:                   **Vidyullatha Lakshmi Kaza**
ICP Repository:         **CS5551_Team1-1_ICP**
Class ID:               **26**
Email ID:               **vkrwc@mail.umkc.edu**

## **OBJECTIVE:**
The main objective of this tutorial is to create a Login Activity, Translate Activity with logout button using Java programming language for Android development.

## **APPROACH**

The homepage of Translate App
![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/Login%20Page.png)


![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/User%20Credentials.png)

After entering credentials click Sign In Button. "CheckCredentials" method will be called and it validates Whether Username and Password matches or not. 

![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/Check%20Credentials%20Code.PNG)

With this activity, we can translate the text from one language to selected language
 
![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/Translate%20Activity%20EN%20to%20SE.png)


![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/Translate%20Activity%20EN%20to%20T.png)


## **CODE SNIPPETS**

Spinners provide a quick way to select one value from a set. In the default state, a spinner shows its currently selected value. Touching the spinner displays a drop-down menu with all other available values, from which the user can select a new one.

In translate activity, we added two spinners one is for the language we want to type and another is for the language which we want to translate. Two buttons one is for convert and other is the logout button. 
 
![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/Content%20translate%20code-1.PNG)


![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/Content%20translate%20code-2.PNG)

On clicking the logout button logout function will be called and the page will be redirected to login activity.

Here is the code for translate activity. Whenever we select the language the spinner will convert the selected value to the required code using **HashMap**

![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/Translate%20Activity%20code-1.PNG)

![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-4/Documentation/Translate%20activity%20code-2.PNG)


## **REFERENCES**
https://alvinalexander.com/android/android-cheat-sheet-main-concepts
https://www.tutorialspoint.com/android/index.htm
https://developer.android.com/guide/topics/ui/controls/spinner



**Differentiate – implicit and explicit intent**

**INTENT:** 

An Intent is an "intention" to perform an action. It is a message to say you did or want something to happen. 

**EXPLICIT INTENT:** 

We use an explicit intent to start a component in our own app. Explicit intents specify the component to start by name (the fully qualified class name).

**IMPLICIT INTENT:** 

In Implicit intent we declare a general action to perform which allows a component from another app to handle it.

**Differentiate – Linear, Framed, Relative & Constrained layouts**

**Linear Layout**

In Linear Layout all the elements are displayed in a linear fashion either horizontally or vertically.

**Relative Layout**

In a Relative Layout, every element arranges itself relative to other elements or a parent element.

**Constraint Layout**

Constraint Layout allows us to create large and complex layouts with a flat view hierarchy (no nested view groups).

**Frame Layout**

Frame Layout is designed to block out an area on the screen to display a single item.

**Do the android apps have main() – Justify your answer in either case**

There's one, but we don't need to see it. The entry point for an activity is the onCreate() method, so all initialization is normally done in there. The first activity run by our app is normally specified in the manifest included in each package. The launch point is specified in this manifest. Android uses the Java language but executes using a modified runtime model.



