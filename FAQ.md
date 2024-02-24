### &#10090; ! &#10091;&nbsp;&nbsp;Important Notice

**First step for any issue is to make sure you are running the latest official version** (currently version [0.5.0](https://github.com/popcorn-official/popcorn-desktop/releases) for desktop and version [0.3.6](https://github.com/popcorn-official/popcorn-android/releases) for Android and AndroidTV)

**There are also other apps using the same name,** if your app shows popups or asks for money its not our version. Download the official app or find support for your app on its own forum/site/repo/subreddit.

***

<details><summary>&nbsp;<b>What is Popcorn Time and how does it work ?</b></summary>

Popcorn Time is a multi-platform, free software BitTorrent client that includes an integrated media player. It doesn't host any content itself, instead it streams video content through torrents with the content and metadata being provided by various third-party providers/APIs.  

This basically means that you download small parts of the content from another user while sending the parts you already downloaded to someone else. Then, you can watch those parts while the next ones are being downloaded in the background. This exchange allows the content to stay healthy. Once the movie is fully downloaded, you continue to send parts to other users until you stop or remove that torrent and, unless set otherwise, everything is deleted when you exit the app.
</details>

<details><summary>&nbsp;<b>Website not loading</b></summary>

Some ISPs may block the website url. Make sure it's currently online by checking with a service like 'Down for Everyone or Just Me' and if it is the issue is most likely an ISP block. Use a DNS change or a VPN to bypass it.
</details>

<details><summary>&nbsp;<b>Which installer to choose ?</b></summary>

Find the installer(s) suitable for your Operating System and architecture (32/64bit) then ones with filenames ending in `-0.44.5` run on the old NW.js version (0.44.5) while the ones without it run on the new NW.js version (0.82.0). If after narrowing it down using the above there are still multiple available installers you can choose whichever you prefer/works best for you since only the installation method differs and they will otherwise produce the same result.
</details>

<details><summary>&nbsp;<b>What is NW.js and the different versions ?</b></summary>

NW.js is the application runtime Popcorn Time runs on. Its basically Chromium and Node.js combined so in terms of using this app you can think of Popcorn Time as a big locally hosted website which is where Chromium comes in, its the browser and which also includes a lot of modules doing all the necessary stuff a simple website and a browser couldn't otherwise do and is where Node.js comes in.

A newer version of NW.js means newer Chromium and Node.js versions and all that entails. (you can check their own changelogs for specific changes between versions but like most software the general rule is that newer is better). Adding to that some Operating Systems will have issues even running some versions, either because the OS is new and the NW.js version is too old (e.g the latest macOS versions and version 0.44.5) or because the NW.js version is new and the OS is too old with support for it dropped at some point (e.g Windows 8 and earlier and version 0.82.0). In these instances it comes down to getting the one that supports your OS. Other than this though, the NW.js version they run on, both new and old NW.js builds are the otherwise the same and have the same features, functions and options.
</details>

<details><summary>&nbsp;<b>Popcorn Time not starting</b></summary>

If you've already selected the correct installer(s) as detailed above, try clean installing the app. You can do so by first uninstalling any previous installations then deleting any folders/files that might be left behind. (you can backup your settings/bookmarks/watched databases and restore them later after the issue is resolved).

Also, for now if you are running a macOS arm build, depending on your download method due to the way they are produced you might need to manually remove the quarantine flag with `xattr -cr /path/to/application.app` (open issue [#2762](https://github.com/popcorn-official/popcorn-desktop/issues/2762))
</details>

<details><summary>&nbsp;<b>Popcorn Time has weird issue(s)</b></summary>

Try flushing your databases. You can do so from the settings page or by manually deleting the database files. (if you want you can first backup them then if the issue is resolved selectively restore them until you find what caused it). If the issue isn't resolved by this check the previous section about clean installing.  

If the above still don't resolve the issue check the 'Issues' section of the GitHub repo to see if there is a relevant open issue there and if there isn't one if you want, create one with any available information so that others can also try to replicate it and determine if its a widespread issue with the app that needs attention.
</details>

<details><summary>&nbsp;<b>Movies / Series / Anime list not loading</b></summary>

In the Settings, find the API server section and make sure the API list that popups when you press the relevant field is updated with the latest working API urls. You can do so either by enabling the automatic update, manually updating it, or just adding the urls in. After that just select them and restart the app when prompted.  

If after doing this you still get a "The remote movies API failed to respond.." error try and open the urls directly in your browser. If they still wont load the issue is most likely an ISP block. Use a DNS change or a VPN to bypass it.
</details>

<details><summary>&nbsp;<b>Movie / Series / Anime unavailable</b></summary>

Use the search function in the Torrent Collection tab. You can also copy/paste or drag/drop magnet/torrent links from elsewhere. If it's a series try searching for a full season torrent instead of individual episodes, they are usually better seeded.
</details>

<details><summary>&nbsp;<b>Download not starting</b></summary>

If the movie/episode has good health (green health dot) then something is blocking the connection. It might be something locally on your system/network or it might be your ISP in which case you might need a VPN. If you already have a VPN make sure you are connected to a server that supports p2p.  

If the movie/episode has bad health (red health dot) then use the 'more..' function or the Torrent Collection tab as detailed above. You could also try enabling 'Protocol Encryption' in the settings, it will allow you to connect to more peers (any that also use PE/MSE) but might also result in increased CPU usage and/or UI lag spikes.
</details>

<details><summary>&nbsp;<b>No subtitles</b></summary>

If you have already created an [OpenSubtitles.org](https://www.opensubtitles.org/) account and connected it to Popcorn Time and still nothing has subtitles it might be that they are having some issues or doing maintenance. If it persists check your connection to their website and REST API urls.
</details>

<details><summary>&nbsp;<b>No sound using the build-in player</b></summary>

Unfortunately since NW.js doesn't support proprietary codecs and the added available prebuild libraries don't include a few commonly used audio codecs you might run into this issue if using the new NW.js build. The old version overcomes this by being a custom compiled build using scripts and a process that cant for now be replicated for the new one (open issue [#2062](https://github.com/popcorn-official/popcorn-desktop/issues/2062))  

Some workarounds include using a supported external player (e.g VLC, list of all supported players by pressing the `?` icon in the dropdown menu next to the 'Watch now' button in the app), finding a different video/torrent that the audio will play (e.g change the quality, use the 'more..' function, or the Torrent Collection tab) or ultimately if you just prefer using the build-in player without having to deal with this issue at all use the old NW.js build of the app.
</details>

<details><summary>&nbsp;<b>Which external players are supported ?</b></summary>

Popcorn Time currently supports VLC, Fleex player, MPlayer, MPlayerX, MPlayer OSX Ext., IINA, Bomi, mpv, mpv.net, MPC-HC, MPC-BE, SMPlayer, BSPlayer &  PotPlayer.  

There is also support for Chromecast, AirPlay* & DLNA devices (open issue [#1433](https://github.com/popcorn-official/popcorn-desktop/issues/1433))
</details>

***