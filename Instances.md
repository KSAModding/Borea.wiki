# Instances

By the end of this page you know what an instance holds, where it lives on disk, and how
to keep several of them.

## What an instance is

An instance is one game setup. It has its own mods, its own saves, its own vehicles, its
own game settings and its own launch arguments. Switching instance switches all of that
at once.

The game's own profile, the one you get without Borea, is left alone. Borea never
installs into it.

One instance is **active** at a time. Home launches the active instance, and an install
goes into it unless you say otherwise.

## Where the files are

By default Borea keeps its own data in a folder next to your user data, and the library,
meaning the instances and the backups, in the same place:

```
Borea/
  Instances/
    <instance id>/
      mods/           the mods of this instance
      saves/          its saves
      Vehicles/       its vehicles
      settings.toml   the game settings of this instance
      exports/        mod lists you exported
  Backups/            backups of saves and vehicles
  Loaders/            the mod loaders Borea installed
  Logs/               Borea's own logs
```

You can move the library somewhere else, for example to another drive, in Settings,
Game, or with `borea settings set library <directory>`. Borea moves what is there.

## The shared mod store

With the shared mod store on, which is the default, a mod release is stored once and
every instance that uses it links to the same files. Ten instances with the same mod cost
the space of one.

Turn it off in Settings if you would rather every instance keep its own copy. The
equivalent on the command line is `borea settings set shared-store off`.

## Several instances

A second instance is useful when you want to try something without disturbing a game you
care about, when a pack pins versions you do not want everywhere, or when you play one
save with mods and another without.

Common moves:

- **Duplicate** an instance to get the same mods, versions and enabled flags under a new
  name, which is the safe way to experiment.
- **Rename** one when its purpose changes.
- **Delete** one when you are done with it. This removes its folder, its saves, its
  vehicles and its backups, so export anything you want to keep first.

The same from the command line, with the full list in the
[README](https://github.com/KSAModding/Borea/blob/main/README.md#command-line):

```sh
borea instance list
borea instance create "Career"
borea instance duplicate "Career" --name "Career test"
borea instance activate "Career test"
```

## Mods you installed by hand

If an instance has mod folders Borea did not install, it can find them and record them as
the release they match, so updates and removal work normally afterwards. Start with
`borea instance scan <instance>` to see what it found.

## See also

- [[Installing mods]]
- [[Saves and vehicles]] for backups and for importing your existing profile
- [[Sharing]] for moving a setup to another computer or another person
