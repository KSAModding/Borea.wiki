# First run

By the end of this page you have Borea running, an instance with a mod in it, and the
game started through Borea.

## 1. Get Borea

Download the App archive for your platform from the
[releases page](https://github.com/KSAModding/Borea/releases/latest). The builds are not
code signed yet, so the first start takes one extra step on Windows and macOS. That step
is written out per platform in the
[README](https://github.com/KSAModding/Borea/blob/main/README.md#downloads), and the
short version is:

- **Windows.** Right-click the zip, Properties, tick Unblock, then unpack and run `borea.exe`.
- **Linux.** Unpack and run `./borea`.
- **macOS.** Unpack and run `./borea` from Terminal the first time, not from Finder.

Put the folder somewhere it can stay, because Borea updates itself into the folder it
runs from.

> Why the warning: the build is not signed yet, so Windows and macOS do not recognise the
> publisher. You can check that a download is genuine with the checksums and the build
> attestation, both explained in the
> [code signing policy](https://ksamodding.github.io/Borea/code-signing.html).

## 2. Point Borea at the game

Borea looks for the game by itself at start. If it found it, Home shows the installed
build and you can skip ahead.

If it did not, open Settings, Game, and choose the folder that holds the game program.
That is the folder with `KSA.exe` on Windows.

## 3. Make an instance

An instance is one setup: its own mods, saves and vehicles. On Home, create one and give
it a name that tells you what it is for, like "Career" or "Testing".

Your existing game profile is not touched by this. If you already have mods installed by
hand and want them in an instance, see [[Saves and vehicles]] for importing your profile.

## 4. Install a mod

Open Discover, find a mod, open it and install it. Borea works out what else that mod
needs and installs it too, and it installs a mod loader if the mod needs one.

New mods are installed into the active instance. If something is missing after an
install, the Tasks page shows what Borea did and why it stopped.

## 5. Launch

Press Play on Home. Borea starts the game through the mod loader with the instance you
chose. If the launch fails, Borea tells you which mod broke it and offers to disable it,
and the game log is in the App rather than somewhere in your filesystem.

## What next

- [[Installing mods]] for versions, pinning and enabling or disabling a mod.
- [[Instances]] for a second setup, and for where the files live.
- [[Updating]] for keeping mods and Borea current.
- [[Troubleshooting]] when a step above did not go the way it reads.
