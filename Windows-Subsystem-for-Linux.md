### Requirements
To instal the *Windows Subsystem for Linux*, you must be on **Windows 10** and at least have **Build 16215** or later installed.

### Installing WSL
I will explain how to install Windows Subsystem for Linux so even an idiot can do it.
#### Step 1 - Run the PowerShell as Administrator
- Open up the **Start Menu**
- Start typing in `PowerShell`, while doing so, you will see a list of items pop up.
- Once you see `PowerShell` in the list, <kbd>Right Click</kbd> on it.
- After doing so, the *Context Menu* will pop up.  Once open, <kbd>Left Click</kbd> on `Run as Administrator`.
- You may be prompted with by a dialog asking you to confirm your action.  If so, confirm your action by <kbd>Left 
  Clicking</kbd> the *positive* response.  When I say *positive* response, I mean `Yes` or `Ok`.  <sup>In this 
  situation</sup>

A window with a Blue background and Yellow text should now be opened.  If it's a different color, it's because you changed it.  
#### Step 2 - Enable Optional Features
- Copy and paste the following code into the `PowerShell` window.  **<sup>NOTE: You will not be able to press 
  <kbd>CTRL</kbd> + <kbd>V</kbd> in the `PowerShell`!</sup>**
   ```PowerShell
   Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
   ```
   If you're having trouble pasting the following code, or just don't know how, there are multiple ways to do so.  Here is 
   a list of a few ways:
   - <kbd>Right Click</kbd> anywhere in the `PowerShell` window *<sup>(After copying the above code)</sup>*  That *should* 
     paste the contents of the clipboard into the `PowerShell`.

     <sup>NOTE: Sometimes when using <kbd>Right Click</kbd> to paste, the code will automatically be executed.  I have no 
     idea why this happens and I have no idea how to avoid it.  This however is not a bad thing.  It will not ruin the 
     process of installing the **WSL**.  **If** the pasted code doesn't look like intended, you can press the <kbd>Up</kbd> 
     arrow on the keyboard to select the previous executed operation.</sup>

     <sup>If the pasted code executed and executed successfully, you can skip the next part in this section, and continue 
     onto [Step 3](#step-3---restart-your-computer)</sup>
   - If that fucks up and doesn't look like how it should, you can instead <kbd>Left</kbd> or <kbd>Right Click</kbd> the 
     *Blue* `PowerShell` Icon located in the **Top**, **Left** corner of the Window.  This will open another *Context Menu*

     Once *Context Menu* has appeared, <kbd>Left Click</kbd> on `Edit`.  A submenu should now have popped up.  Once the 
     submenu has opened, <kbd>Left Click</kbd> on `Paste`.  The contents of the clipboard *should* now be pasted into the 
     `PowerShell`.

  After following these steps, you *should* now have pasted the code above into the `PowerShell`
- If successful, you can now press <kbd>Enter</kbd> and continue to the next step
#### Step 3 - Restart your computer
You're almost done...*ish*.  You successfully executing the code above, you will be prompted to restart your computer.
>JUST DO IT

<sup>NOTE: If you refuse to restart your computer, open up an issue saying that the instructions I gave you didn't work..  I will call you stupid</sup>

Once you've boot your computer back up and logged back in, you can proceed to the next.
#### Step 4 - Open Microsoft Store
You have two options on how to open the **Microsoft Store*
##### Option 1 - Goto the site
The following link <sup>Not the next one, but the one after that</sup> will not only take you to the **Microsoft Store**, but it will take you to the app page for [Debian GNU/Linux](https://debian.org "debian - The universal operating system").  <sup>More on that later</sup>

When navigating to the following link, you will be asked *Open Microsoft Store?*.  You can check the checkbox where it says *Always open these types of link in the associated app* if you would like.  Personally I didn't because getting [Debian](https://debian.org "debian - The universal operating system") was the first and only time I ever used the **Microsoft Store**.  When the dialog pops up however, choose to check the box or not, then <kbd>Left Click</kbd> on `Open Microsoft Store` <sup>If you're given the option too.  If not, continue to [Option 2](#open-the-store-app)</sup>

[Here's the link that I said would be not the next one, but the one after that, but not actually because there were a few more](https://www.microsoft.com/store/apps/9MSVKQC78PK6 "Debian GNU/Linux")
