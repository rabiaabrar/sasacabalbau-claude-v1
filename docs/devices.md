# Device map

The only devices these automations use. Everything else in Home Assistant can be ignored for now.

| Google Home name | Entity ID |
|------------------|-----------|
| Lounge TV | `media_player.living_room_lounge_tv` |
| Lounge Speaker | `media_player.lounge_speaker` |
| Child's room speaker | In `secrets.yaml`, as `child_speaker` |
| Red light (plug) | Missing from HA |
| White light (plug) | Missing from HA |
| Lounge 1, 2 and 3 | Missing from HA |

The TV appears twice. This one is the Android TV Remote entry, which can turn the TV off. The other, `media_player.lounge_tv`, is for casting.
