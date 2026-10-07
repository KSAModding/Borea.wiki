# Troubleshooting

The problems people actually hit, and what to do about each. If yours is not here, ask in
the [Discord](https://discord.gg/nt4fK4QuTz) or open an
[issue](https://github.com/KSAModding/Borea/issues).

## Windows says "Windows protected your PC"

The builds are not code signed yet, so Windows does not recognise the publisher. Right-click
the zip before unpacking it, open Properties and tick Unblock, then unpack it again into a
new folder. If the dialog is already in front of you, choose More info, then Run anyway.

If Smart App Control blocked it there is no "Run anyway", so go back and unblock the zip
first.

The warning comes back with every new version until signing is in place. You can check a
download is genuine with the checksums on the release page, and with
`gh attestation verify`, both described in the
[code signing policy](https://ksamodding.github.io/Borea/code-signing.html).

## macOS refuses to open Borea

Start it from Terminal the first time, not from Finder: unpack the archive, then run
`./borea` inside the unpacked folder. The macOS builds are for Apple silicon, and Intel
Macs are not supported.

## Borea cannot find the game

Open Settings, Game, and choose the folder that holds the game program. If you moved the
game after Borea found it, set it again there. `borea game check` reports what Borea
assumes about the installation and exits with an error when one of those assumptions is
broken.

## A mod is installed but the game does not load it

Three usual causes, in order of likelihood.

1. **The mod is disabled.** Borea enables what it installs, so this happens when you
   disabled it yourself, or when it arrived disabled from an imported mod list or an
   imported game profile, which both keep the state they came with. Enable it on the
   instance page or with `borea enable <mod-id>`.
2. **The mod loader is missing.** Code mods need a loader, usually StarMap. Borea installs
   one when an install needs it, but an instance that was built by hand may not have one.
   See [[Launching]].
3. **You are looking at another instance.** Check which instance is active.

## The launch failed

Borea shows why, names the mod that broke it where it can, and offers to disable that mod.
The game log is in the App, so you do not have to find it on disk. If the launch produced
no output at all, that usually means the loader never started, which points back at the
loader rather than at a mod.

## A mod folder is gone, or Borea says a mod is missing

`borea instance scan <instance>` lists mod folders Borea did not install and recorded mods
whose folder has disappeared. Reinstalling the mod from Discover puts it back.

## Discover is empty, or says the index is offline

Borea reads the content index over the network at start. If the request failed, Discover
shows what it had last time. Refresh it from Discover once you are online again. Nothing
is lost by this, and installs you already made keep working.

## Everything is slow, or an operation seems stuck

The Tasks page shows what Borea is doing and what it did, including the reason an
operation stopped. A download that cannot finish usually means the mod's host is down,
and the task names the host.

## Where the files and logs are

```
Borea/Logs/                 Borea's own logs
Borea/Instances/<id>/       one instance, with mods, saves and Vehicles inside
Borea/Backups/              backups of saves and vehicles
```

Borea keeps that folder next to your user data by default, and the library can be moved
in Settings, Game. See [[Instances]] for the full layout.

## Reporting a problem

Say which version of Borea, which platform, and what you did. An export of the instance's
mod list, from [[Sharing]], makes a mod conflict much easier to reproduce. If you think
you found a security problem, use the private path in
[SECURITY.md](https://github.com/KSAModding/Borea/blob/main/SECURITY.md) rather than the
tracker.
