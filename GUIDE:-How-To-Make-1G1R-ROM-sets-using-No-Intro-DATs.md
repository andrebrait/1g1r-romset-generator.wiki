# Intro

This project came about due to the combined shortcomings of the current ways one could generate a 1G1R ROM set, which you can read about [here](https://github.com/andrebrait/1g1r-romset-generator/blob/master/README.md#motivation). It's quite simply named _**1G1R ROM set generator**_ as that's quite simply what it does: it generated custom 1G1R ROM sets.

The TL;DR version is:

1. There are issues with how ROM management tools generate 1G1R sets
2. Batch scripts are nice but _inflexible_

___
# The Guide

1. Download and install [Python 3](https://www.python.org/). If you're on Linux, chances are you already have it.
    - Note for **Windows** users: check the box that says _**Add Python 3.X to PATH**_ to make things easier for you in the steps ahead.
    - For some systems, such as **Windows**, you might need to replace the `python3` part of the commands with just `python`.
2. Don't be afraid of the command-line! It's a lot easier than it looks, even on Windows!
3. Grab the latest release of my tool [here](https://github.com/andrebrait/1g1r-romset-generator/releases/latest).
4. Unzip it somewhere. It doesn't really matter where, but make sure to keep both `.py` files in the same folder!
5. Go to [this page](https://datomatic.no-intro.org/?page=download&fun=xml) on Dat-o-Matic.
6. In the upper left corner you should see a drop-down menu with a video game system's name. Click on that and change it to the system you want.
7. Check the "Default parent if there is no p/c info" (always do this as **some games will be missed if it isn't done**).
8. Repeat Steps 6 and 7 until you have a DAT for every system you want.
    - To make your life easier, unzip the DATs to the same folder as you unzipped the tool.
9. Open a _command-line prompt_ or _Power Shell_ on the folder you unzipped the tool. On UNIXes, any terminal emulator will probably do.
    - On Windows, you can hold `Shift` and `Right-click` an empty space in the folder you extracted the tool to and an option to open the command-line prompt or PowerShell in that folder will appear.
10. If this is your first time doing this, reading the next section is highly recommended. If you know what you're doing, go to the _**Generating the 1G1R set**_ section.

___
## Previewing the resulting set

As this tool has a number of options, it's often useful to preview the generated set before actually generating it. Doing that is very simple.

The most basic way of doing that is by giving the tool the DAT file (with the `-d` option) and also at least one region for filtering the resulting set (with the `-r` option). More than one region can be given and they'll be filtered in the order they appear.

Example: given you have a DAT named `Nintendo - Nintendo Entertainment System (Parent-Clone) (20200127-000518).dat` on the same folder as the tool, and you'd like to generate a set that contains only North-American and European ROMs, but _preferring American ones_, you can run:

```
python3 generate.py -r USA,EUR -d "Nintendo - Nintendo Entertainment System (Parent-Clone) (20200127-000518).dat"
```

- Notice the _quotation marks_. They are _**necessary**_ if the file's name or path contains spaces!
- Notice the order in which the regions `USA` and `EUR` appear in the `-r` option.

You should see in your screen a list of ROMs. This is the ideal set of files for the options you chose. 

There are many ways you can customize the resulting set. Check the full list of options [here](https://github.com/andrebrait/1g1r-romset-generator/blob/master/README.md).

One quirk here is that you might not have all files for the _perfect_ 1G1R set, but you might have ROMs that are also good candidates. To check for the ones you do have, let's use the `-i` option to let the tool know where to look for ROMs. In the example, let's assume you keep your ROMs in the folder `Emulation/ROMs/NES` inside your Downloads folder, in `zip` files (we can tell the tool to use a specific file extension with the `-e` option):

```
python3 generate.py -r USA,EUR -e zip -d "Nintendo - Nintendo Entertainment System (Parent-Clone) (20200127-000518).dat" -i "C:\User\andre\Downloads\Emulation\ROMs\NES"
```

It should now look into your folder and check the candidate ROMs you have. If you don't have the best ones, it'll warn you about it and it'll look for the next best possible choice. If you have no candidates at all, it will also warn you.

- Note that this will also take into account _Prototype_, _Beta_, _Sample_, _Demo_, _Program_, _Unlicensed_ and _BIOS_ ROMs. In order to exclude those, use the options `--no-proto`, `--no-beta`, etc., or `--no-all` to filter all of them out in one go.

After you are satisfied with your preview, we can finally generate our set!

___
## Generating the 1G1R set

In order to generate the set, we need:

1. The DAT file, provided with the `-d` option
2. The desired Regions, provided with the `-r` option
3. The place where you keep your ROMs, provided with the `-i` option
4. A place to put the resulting set of ROMs, provided with the `-o` option
5. Other options, if you want to further customize your set.

The following command will generate a NES 1G1R set for the regions USA and EUR, as well as ROMs from other regions as long as the game is in English (with the options `-l en` and `--all-regions-with-lang`), excluding pre-release ROMs (that is, prototypes, betas, unlicensed games, etc., with the `--no-all` option), BIOSes and Programs. It'll read the ROMs in `zip` files from the folder after the `-i` option and it'll copy the best matches to the folder after the `-o` option. We are also going to avoid Virtual Console and GameCube Edition ROMs by using the blacklist option `-b`.

```
python3 generate.py -r USA,EUR -l en -e zip -b "Virtual Console,GameCube" --no-all --all-regions-with-lang -d "Nintendo - Nintendo Entertainment System (Parent-Clone) (20200127-000518).dat" -i "C:\User\andre\Downloads\Emulation\ROMs\NES" -o "C:\User\andre\Downloads\1G1R\NES"
```

- Note: by default, the tool will _copy_ the files to the destination folder. If you'd like the tool to _move_ them, use the `--move` option.

___
## Tweak your 1G1R ROM set to your liking

Sometimes, you can have some very specific set of requirements. Let's say you prefer European ROMs in French and that you would like to have the earlier revisions of the games instead of the latest ones. The good news is that this is exactly why I created this tool in the first place. Check out the whole set of options it has and think of how you can combine them to achieve what you want:

```
Usage: python3 generate.py [options] -d input_file.dat
Options:
        -h,--help               Prints this usage message
        -r,--regions=REGIONS    A list of regions separated by commas. Ex.: -r USA,EUR,JPN
        -l,--languages=LANGS    An optional list of languages separated by commas. Ex.: -l en,es,ru
        -d,--dat=DAT_FILE       The DAT file to be used
        --no-bios               Filter out BIOSes
        --no-program            Filter out Programs and Test Programs
        --no-proto              Filter out prototype ROMs
        --no-unlicensed         Filter out unlicensed ROMs
        --no-beta               Filter out beta ROMs
        --no-demo               Filter out demo ROMs
        --no-sample             Filter out sample ROMs
        --no-all                Apply all filters above
        --all-regions           Includes files of unselected regions, if a selected one if not available
        --all-regions-with-lang Same as --all-regions, but only if a ROM has at least one selected language
        -w,--language-weight=N  The degree of priority the first selected languages receive over the latter ones. Default: 3
        --prioritize-languages  If set, ROMs matching more languages will be prioritized over ROMs matching regions
        --early-revisions       ROMs of earlier revisions will be prioritized
        --early-versions        ROMs of earlier versions will be prioritized
        --input-order           ROMs will be prioritized by the order they appear in the DAT file
        --prefer-parents        Parent ROMs will be prioritized over clones
        --prefer-prereleases    Prerelease (Beta, Proto, etc.) ROMs will be prioritized
        -b,--blacklist=WORDS    ROMs containing these words will be avoided. Ex.: -b "Virtual Console,GameCube"
        --ignore-case           If set, the blacklist will be case-insensitive 
        -i,--input-dir=PATH     Provides an input directory (i.e.: where your ROMs are)
        -e,--extension=EXT      ROM names will use this extension. Ex.: -e zip
        -o,--output-dir=PATH    If provided, ROMs will be copied to an output directory
        --move                  If set, ROMs will be moved, intead of copied, to the output directory
        -v,--verbose            Prints more messages (useful when troubleshooting)
        --debug                 Prints even more messages (useful when troubleshooting)
```

___
## You're done!

After all that, you should now have a nice 1G1R set that's tailored to your taste! 😉

Just let me know in the comments if you have any issues regarding that. Issues with the tool itself can also be reported on [its page on GitHub](https://github.com/andrebrait/1g1r-romset-generator/issues).