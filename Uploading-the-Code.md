Now that you've finished wiring your Arduino to the Nokia screen, let's get started on programming the screen to display something.

* **Please raise your hand if you get stuck or lost at any point**

## Step 1: Download the project
To download, click the "Clone or download" button on the main page.

![download Button](https://i.imgur.com/lfqiiIG.png)

## Step 2
Then, click "Download ZIP" to download the entire project as a zipped file.

![download Zipped](https://i.imgur.com/mFGaqsX.png)

## Step 3
Next, go to your downloads folder (or default download location) and extract the file. I used 7-zip.

![unzip](https://i.imgur.com/Zt9Y6VQ.png)

## Step 4
Once you have the extracted documents, go to the project root and double click "NokiaScreen.ino" to open it with the Arduino IDE

![Nokia.ino](https://i.imgur.com/CukRZv6.png)

## Step 5
Now go to the options bar under "Sketch -> Include Library -> Add .ZIP Library..."

![adding library](https://i.imgur.com/Bvuc8t3.png)

## Step 6
Then select each of the libraries in the "Libraries" folder in the root of the project directory. You will have to navigate to the location where you downloaded the project.

> **Note: You will need to do this twice in order to include both the GFX and PCD8544 libraries.**

![Libraries](https://i.imgur.com/cKN7nYw.png)

## Step 7
Now that you have both of the libraries added to your project, make sure you have the correct board selected. You can find this option under "Tools -> Board: ... -> Arduino/Genuino Uno" 

> It should be set to "Arduino/Genuino Uno" by default, but if it isn't please change it.

![Board](https://i.imgur.com/groIxYw.png)

## Step 8
Next, make sure you have the correct port set up. This may differ from computer to computer, however mine is set to "COM6". You can find this option under "Tools -> Port: ... -> COM6"

![COM port](https://i.imgur.com/79i02Ea.png)

## Step 9
Now, verify the code by clicking the check button in the upper left hand corner of the window.

![compiling](https://i.imgur.com/KCH33md.png)

## Step 10
Finally, it's time to upload the code onto the Arduino. Click the right arrow key button next to the verify button in the upper left hand corner of the window.

![uploading](https://i.imgur.com/5oNJFuU.png)

## Finishing up
If everything worked, you should have a screen that will display a number of different animations and light up the back light. If you had an error while trying to upload, please raise your hand.

![gif](https://media.giphy.com/media/1tEhQC0EAb8Ji/giphy.gif)

Congratulations! You now have a working Nokia screen. Feel free to play around with the source code to understand how it works so you can create your own cool animations. If you accidentally break everything, don't fret, you can go back to the main page to download the original source code again.