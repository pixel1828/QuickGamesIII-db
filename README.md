# QuickGamesIII-db
### QG3's creation
Earlier this year (2026), I released Quick Games. It was a plain HTML file with some links to games. The main idea was that you could embed any game with an `<iframe>` without downloading any SDKs or having any branding in the embed. After reverting an early version of RATS! by Sean O' Connor, I put that older version of the repo in a branch called "old". The main branch of Quick Games became Quick Games II (QG2).

After the game list got really long, and a few games weren't complete, I decided to discontinue Quick Games. I took down the main site Quick Games II called home (pixel1828.github.io/quick-games/index.htm) and it's alternate version (quick-games-bypuffin.vercel.app). I then decided that Quick Games couldn't be completely abandoned, as it was my entire focus on most of the year. So, I created a folder on my computer called "remindtorename_QuickGamesIII", and started developing there.

### The way apps work there
In QG3's source code folder, there's a subfolder called dat, in which lies `v2.json` (list of apps) and another JSON file I can't remember the name of. The main library page fetches v2.json, and displays the apps in the game library. Clicking on an app brings you to that app's info page, where you can select a version, and execute it.
QG3 also doesn't follow QG1's main idea, that apps could be embedded in another person's website, since embedding <whatever the domain will be>/viewapp#<app id, for instance 1-01> would show the info page, and I'll likely compile it to NW.js or Electron instead of keeping it as a website.

### Enough about QG3, what is _this_ repo for?
As I said before, there were game links in the original QG1 (and QG2) that weren't working and needed development. This is where we store games that are being developed, and when they're ready, they get deployed to the main site. From this repo, you can download the game's files and run them in your own website, although you'll need to fix them yourself for that. An example of a game that needs working is _Fling A Thing_, which has a payload that shows an ad before running the actual game. In that wrapper SWF is an encrypted SWF file. I had to decompile the payload wrapper SWF and decrypt the binary SWF inside it, and download the decrpyted copy. Fixing SWF files also means removing any AIR-related code and replacing it with web-safe code.

### What happens after a game gets deployed?
The app stays in this repo. Sometimes the files in this repo use an older version, and may need you to fix them. The `contents.txt` file is also updated to contain the date it was deployed to QG3.

### When will QG3 be public?
I don't exactly know when, but maybe in a few months. It'll take a month at the least, and a year at the most. That said, it's going well so far. I have to also include my custom-made Scratch emulator for running .sb3 files directly in QG3.

## Fun facts
- QG3 will **not** use Ruffle to play SWFs. Instead, QG3 will use a half-custom SWF emulator that uses Ruffle as the starting point, similar to Proton being a mod of Wine.
- The styling in QG3 is meant to look like Windows 98 or any older program from around that time.
- QG3 will be able to run DOS programs, unlike QG2.
- The other main idea of QG1 and QG2 will carry into QG3, being that this is a resurrected niche media/lost media collection.
- I'll probably work harder on QG3 than I ever did with QG1 and QG2, not only on the program itself, but on collecting the niche/lost media.
- If you ever come across QG3 (you came across it already, technically), spread it to anyone you know that would like it. If you want.
- QG2 and QG1 were called `quick-games-bypuffin` because this is technically a product of Puffin Studios.
- CrazyGames is our worst enemy and sanitizing/removing the SDKs from wherever we got them.
- I might not put Melon Sandbox in it because getting out `MelWebSDK` is SOOOOOOO hard.
