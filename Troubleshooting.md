## Construction will not start

- Hold a Siegeworks blueprint and an Axiomata construction hammer.
- Aim at a block rather than empty space.
- Clear enough ground and vertical space for the full machine preview.
- Move entities and other constructions out of the preview volume.
- Check the server's deployment limit for that engine.

## A construction hit is rejected

Right-click the highlighted section itself. The material may be in your inventory, but hitting another part of the preview does not advance the current stage.

## Loading stops

Stay within nine blocks and keep the requested item in the same hand until the progress finishes. Death, moving away, changing the held item or changing the machine's state cancels only the current stage.

## A machine will not move

- The tower crossbow, trebuchet and siege ladder are stationary by default.
- Check both the speed and matching turn rate in `siegeworks-server.toml`.
- A directly operated siege tower needs the configured minimum crew.
- A draft mount must be tamed and saddled where applicable before attachment.
- A machine being dismantled cannot be operated.

## A weapon will not fire

- Complete the loading stages in the order shown by the action bar.
- Wait for winding and recovery to finish.
- Tower crossbows and arcballistas fire with `Space` while mounted.
- Field guns fire when the final flint-and-steel stage completes.
- A mounted mangonel fires with `Space`; it can also be used from the ground when ready.
- A trebuchet fires with an empty-hand right-click after winding.
- A hwacha needs at least one rocket before it can be ignited.

## The mantlet will not dismount

`Shift` closes the shutter while operating a mantlet. Double-tap `Shift` to dismount.

## The siege tower bridge will not respond

Stand on the third floor and right-click with an empty hand. Sneak-right-click changes the landing-angle preset instead of toggling the bridge.

## A machine ignores damage

Built-in profiles accept axes, vindicators, explosions and direct hits from Siegeworks bolts or rockets. Data packs can change the accepted sources.

## Siege weapons no longer damage blocks

Check `[rules.terrain].blockDamage` in the active world's server config. `NEVER` disables block damage; `RESPECT_PROTECTION` also checks the responsible player's block-breaking permissions. Unbreakable blocks and the `siegeworks:projectile_proof` tag are protected regardless of that setting.

## Recruits do not operate a machine

Use a supported Villager Recruits version on Forge 1.20.1. Assign an engineer as operator, provide the machine's ammunition and loading tools, and check access to any assigned supply container. Regular recruits fill pushing or passenger positions, not every operator position.

The **Siege Commands** category shows machine types operated by the selected groups. Look at a particular machine for target-specific commands such as assigning a crew or supply point. Area fire orders are issued through [Recruits RTS Command](Integrations#recruits-rts-command).

## A recruit will not return to the siege tower

Issue a return order and leave the bridge open and still. Recruits on the wall need an accessible edge to enter the bridge; touching the tower's side does not board them. Recruits already on the bridge cross without walking back to an edge. Closing the bridge or moving the tower interrupts a crossing.

## A datapack stopped working after updating

Custom beta.5 profiles need conversion to format 2. Adding `formatVersion` alone does not convert the old fields. Follow [Data Pack Reference](Data-Pack-Reference#reloading-and-updating-from-beta5), then check the resource and pack named in the server log.

## An update notice appears in chat

Set `[updates].showNotice = false` in `config/siegeworks-client.toml` to hide it. The notice is a download link, not an automatic updater; it does not change the installed jars.
