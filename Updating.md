## Updating to beta.9 (in preparation)

Back up the world, then replace Siegeworks and Axiomata on both client and server. Beta.9 requires Axiomata 0.1.0-beta.8.

Physics profiles stay at `data/siegeworks/definitions/projectile_physics/` and `data/siegeworks/definitions/block_materials/`. Keep their existing paths and `siegeworks` IDs in custom datapacks; moving them to `axiomata` would not override the built-in profiles. These profiles still use format 2.

Existing configs do not need to be deleted. For older data formats, see the sections below.

## Updating to beta.8

Back up the world, then replace Siegeworks and Axiomata on both client and server. Beta.8 requires Axiomata 0.1.0-beta.7.

- **Siege ladders** are crafted as a base and built up with the construction hammer; see [Siege Ladder](Siege-Ladder). Drawn ladder blueprints from earlier versions can no longer be used. Ladders already placed, and ladder items, keep working.
- **Incendiary Projectiles** in existing worlds become Incendiary Pots holding the standard filling: three charcoal, three honeycomb and a wick. New pots are filled by hand; see [Incendiary Pot](Ammunition-Guide#incendiary-pot).
- **Datapacks:** blueprint files use a new format, but files in the old format still load. Siegeworks files can now be overridden on every loader. See [Data Pack Reference](Data-Pack-Reference).

## Updating to beta.6

Back up the world, then replace Siegeworks and its required dependencies with the matching builds on both client and server. Beta.6 requires Axiomata 0.1.0-beta.5 or newer. Villager Recruits and Recruits RTS Command integration is for Forge 1.20.1, not NeoForge 1.21.1.

## Configs

You do not need to delete `siegeworks-server.toml`, `siegeworks-client.toml` or Axiomata's configs. Missing settings are added when the loader reads the files; valid existing settings remain unchanged. Both mods now include `configVersion = 1`, independent of their release versions.

New terrain and ownership rules use their defaults unless you change them. The new options are listed in [Server Configuration](Server-Configuration).

## Ammunition in existing worlds

Existing Singijeon stacks load as So-singijeons; Explosive Singijeon stacks load as Jung-singijeons. Their counts and item data are preserved. Newly saved stacks use `siegeworks:so_singijeon` and `siegeworks:jung_singijeon`; the old item IDs remain aliases for loading old saves and references.

## Datapacks

The mod's own profiles come from the new jar. There are no old bundled profile files to replace inside the world.

Custom engine and projectile profiles from beta.5 need conversion to format 2. They are not rewritten automatically. Update them before loading the world; see [Data Pack Reference](Data-Pack-Reference#reloading-and-updating-from-beta5). Old profile fields are rejected, even if a new `formatVersion` is added around them.
