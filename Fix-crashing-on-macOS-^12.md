#### **Before we start, you can watch the video [here](https://youtu.be/3IZid6lBMJM), or follow my instructions.**

# NOT FOR APPLE ARM CHIPS (M1, M2)

As many of you guys know, when you try to open the app on macOS ^12 (Monterey), it closes instantly (crashes).

# Steps

**This is not for windows.**

* Before we start, you need to download [brew](https://brew.sh/) and, [nodejs](https://nodejs.org/en/). **You also need adminstrative permissions on your mac.**

1. Open the terminal. This can be found under applications then utilities. (./Applications/Utilities/terminal.app)

2. In terminal, type "`brew tap popcorn-official/popcorn-desktop https://github.com/popcorn-official/popcorn-desktop.git`", then press enter. It should install PopCorn-Time. _If you get `zsh: command not found: brew` install what I mentioned above. _

3. In terminal, type "`sudo npm install --global yarn`", then press enter. _If you get `zsh: command not found: npm` install what I mentioned above. _

4. After installing yarn, type "`open /usr/local/Homebrew/Library/Taps/popcorn-official/homebrew-popcorn-desktop`". You will see a window pop up. **Do not close it**, we need this for later.

5. Right Click (ctrl + click) then go to "open with" then press textedit. 

6. Find `const nwVersion = '0.<40>'` and replace the line with `const nwVersion = '0.55.0`

7. Scroll down the code and find `manifestUrl:` and `downloadUrl:` And remove the lines.

8. Save the file by going to the top bar and press File then save. Close the window after it saves.

9. In terminal, type "`cd /usr/local/Homebrew/Library/Taps/popcorn-official/homebrew-popcorn-desktop`".

10. Then "`yarn config set yarn-offline-mirror ./node_modules/`"

11. After it finishes installing, type "`yarn install --ignore-engines`".

12. Finally, type in "`yarn build`". This should take a while to build.

13. Install the audio codecs (Only some movies have sounds. We are working on a fix.) you from [here](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbXR0TEFFWjdKVzBJSlRxSVFhNDhtTDI0VmkxQXxBQ3Jtc0tsZGNXNmJqNlJ5cC05cFBPYzllRVYxOHNSRVJJeXNiSWxMakJaMzBtYUNNX0J5X1dqbzd3SFA2c0RWemJrTS12V3dDWUdobGZZMWFfZGJkRDhtdEplOWd3akFLUmVmY25uMFNFbzV4bEhTZkxqbDUwWQ&q=https%3A%2F%2Fgithub.com%2Fiteufel%2Fnwjs-ffmpeg-prebuilt%2Freleases%2Fdownload%2F0.55.0%2F0.55.0-osx-x64.zip) Developers: You cannot use curl with this link.

14. Unzip the file you downloaded

15. In the folder you opened (in step 4) go to `./build/Popcorn-Time/Osx64` and drag the file you downloaded into it. If it asks you to replace, press yes.

16. Open the app, it should launch just fine.


Audio codecs only work for some movies. 