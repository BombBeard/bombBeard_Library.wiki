## Absolute Beginning

*Target Audience*: Those without any exposure to computer programming, or those confused by HelloWorld.

### First things first
    //Lines of code with "//" get ignored by computers. They shouldn't be ignored by you.
    //These are called single-line comments, and are left by programmers to explain things

I recommend perusing over the [definitions page](https://github.com/BombBeard/bombBeard_Library/blob/master/c/exampleCode/definitions.txt) before getting started. Don't worry too much about everything there. Just the first half or less is a good start. The intention with looking at this list of terms is to familiarize you with some of the jargon associated with programming. Therefore it isn't critical that you understand them fully yet.

Now that you've been immersed, let's talk about setting up. We are working with a language named `C`. For a brief explanation for why I chose `C` hop over to the [C language home page](https://github.com/BombBeard/bombBeard_Library/wiki/C-Home-Page). In order to have our written code *DO* anything, we need to get a compiler. Your operating system determines the what/where/how of getting a compiler ready to go. 

If you're on practically any version of Linux/Unix, you should be all set to go.

I *think* Macs are good as well. Don't quote me on that..

Windows... That's where the rub is, so to speak. Windows doesn't have a built-in C compiler, so we will need to acquire one and set it up. There will be a video to guide you through this process soon, but for now these insufficient instructions will have to do.

+ Go to the [MinGW Installer page](https://sourceforge.net/projects/mingw/files/Installer/) and click "mingw-get-setup.exe" This will take you to a SourceForge download page. Don't click anything; before long your download will start automatically.
+ Navigate to your downloads folder and start what was downloaded. For me the file is named "mingw-get-setup.exe". Using the default values is acceptable here since there isn't any ad-ware that I was able to spot. 
+ This is where the tutorial falls apart until I can find the time to finish it properly... [5/21/16] The idea is to select the newest version of "gcc" and leave the defaults alone (I think). 
+ Presuming that you now have gcc installed, we need to update an environment variable for your user. 
    + Open your file explorer and right-click on "My Computer" or "This PC". Select "Properties" from the drop-down menu.
    + Click "Advanced System Settings". Near the bottom right click "Environment Variables".
    + *STOP* What we are about to do is harmless if you change *only* "User variables"
    + Add a new user variable; `"Variable name" gets set to "gcc"`; `"Variable value" click on "Browse File..."` Navigate to where you installed gcc and click ok.
    + Edit your User's path variable. Do not delete anything. I recommend creating a text document on your desktop or something and pasting the values from here into the document for safety. 
    + Add a new value by clicking "New" and typing in as much of the path as you know. You can then click "Browse" to finish. It's important to have a value to edit instead of Browsing immediately, since not having a value results in you overwriting a previous value.
+ Click OK on everything and open a command prompt by either searching for "cmd" in windows or by pressing "Win+R" and typing "cmd" into the resulting window.
+ Type "gcc" into this window and press enter. Theoretically you should see something like

        gcc: fatal error: no input file
        compilation terminated

If so: *GREAT*, you're done! Otherwise... well, I'll have a video up in the future, but until then try uninstalling and reasoning your way through or looking up help/emailing me. Good luck!

Let's move on to the timeless classic of programmers everywhere: [HelloWorld](https://github.com/BombBeard/bombBeard_Library/blob/master/c/exampleCode/hello.c). This program prints the text: 
    Hello World
to your terminal window.