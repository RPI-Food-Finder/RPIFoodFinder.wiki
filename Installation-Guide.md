# Welcome to the RPI Food Finder Installation Guide

## Contents
1. [Flutter](#Flutter)
2. [Android Studio](#Android-Studio)
3. [Visual Studio Code](#Visual-Studio-Code)

## Flutter
Since our stack is just Flutter and Firebase all you need to do is install [Flutter](https://flutter.dev/) to start contributing!

You can follow this guide [here](https://docs.flutter.dev/get-started/install) that the lovely people that developed Flutter created for us. Or you can continue reading the rest of this guide if you want the complete dev environment that I (Anthony Fabius, developer) use to develop RPI Food Finder. 

**WARNING** Follow the [flutter guide](https://docs.flutter.dev/get-started/install) if you are on Linux, MacOS, or ChromeOS. 
I would also recommend following the flutter guide if you're used to downloading software development kits but, if you are not then follow the rest of this guide.

### Flutter Software Development Kit(SDK)
1. Okay to begin head over to this [link](https://docs.flutter.dev/get-started/install/windows) to access the flutter SDK package **WINDOWS ONLY**.

2. Make sure your system requirements match. (They should for the most part so don't go crazy over it)

3. Scroll down a little more until you get to the "Get Flutter SKD" which should look like this:
<img src="https://user-images.githubusercontent.com/67553651/215208463-61f7bb9e-7e7f-44f6-8780-f35bb355268a.png" alt="image" width="800"/>

Click on that big blue button! Your version numbers may be higher than the one on the image but that is fine. As long as the first 2 numbers are higher than or equal to 3.7 you're fine.

4. The SDK comes in a .zip file so you will need to extract it. 

5. After the extraction is finished you can move it to another directory that won't be touched but can be easily accessed. For example my Flutter SDK is in a custom "SDK" folder I made in my documents directory. Keep this path in mind. Mine being .\Documents\SDK\flutter_windows_3.7.0-stable\flutter

6. You will need to update your Path environment. Just follow the guide the flutter devs give us.
<img src="https://user-images.githubusercontent.com/67553651/215575813-1bc32354-244d-40d0-92a0-db5fd5a6a47d.png" alt="image2" width="800"/>

When you do the first bullet point this nice little window should show up on your screen.

<img src="https://user-images.githubusercontent.com/67553651/215578273-24bf5619-122f-4966-8c4d-0f739789e884.png" alt="image3" width="400"/>

Click on environment variables.
Then another window should pop up.

<img src="https://user-images.githubusercontent.com/67553651/215579324-f45b8e45-e323-4e33-a97f-7f7063228085.png" alt="image3" width="400"/>

Click Path (If it doesn't exists make one) then click on edit.
You should be brought to one last screen.
Just click the box that says "new" on the right and paste in the location of your flutter bin folder.
It should have the same path as the sdk but with a \bin after it. For example mine is: .\Documents\SDK\flutter_windows_3.7.0-stable\flutter\bin. Just click on all the buttons that say okay to save and close the windows.

7. Assuming you didn't mess anything up. Open up windows PowerShell or Command Prompt and type in "flutter doctor". Then hit enter to run the command.
After a text dump of stuff you may see something like this.
<img src="https://user-images.githubusercontent.com/67553651/215582691-5a04e10f-fd80-4a64-9fb8-3d0929cb5493.png" alt="image4" width="600"/>

If you do. You downloaded the SDK! Now solve all your issues on your own. The android studio issue will be covered in the next part of this guide.


## Android Studio
Follow this guide if you don't have android studio or need to connect it to flutter.

1. [Download](https://developer.android.com/studio) and [install](https://developer.android.com/studio/install) Android Studio.


2. When you are done run flutter doctor and make sure it is installed. It should look something like this if installed correctly.
<img src="https://user-images.githubusercontent.com/67553651/217076201-599f00d7-728a-4edd-a697-a98352ce0109.png" alt="image5" width="600">

There is a chance you get a "Unable to find bundled java version error"

<img src="https://user-images.githubusercontent.com/67553651/217075126-f4a6c5be-14fd-4d12-891f-b6826c5cf25f.png" alt="image6" width="600" />

To fix this find the location of your android studio directory. Take everything in the "jbe" folder, copy and paste the contents into the "jre" folder(if it exists).

3. Now you need to connect your android studio to flutter.

## Visual Studio Code
This part of the guide is on Visual Studio Code. You can use any IDE you prefer to develop and it is encouraged you use what is comfortable! This is just a place where some Visual Studio Code Extensions are linked to make your developer experience just a little easier.

***Flutter VS Code Extension*** - Dart-Code.flutter : Technically this is the only one you need but we're just gonna use the rest of the wiki page to include some other vs-code extensions.

Comment Extension - aaron-bond.better-comments : You may see some weird "!" and "TODO" after certain comments. This extensions color codes them so they standout from the regular comments. Recommended but not needed.

Spell checker - streetsidesoftware.code-spell-checker : We will laugh at you if you can't spell \s.

Custom Icons - PKief.material-icon-theme : This isn't useful at all but it makes your explorer look prettier.