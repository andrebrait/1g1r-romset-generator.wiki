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


___
## Generating the 1G1R set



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