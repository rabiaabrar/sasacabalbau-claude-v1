# Automation inventory

What moves from Google Home to Home Assistant (HA). Family times, names and messages are kept out of this public repo, in `secrets.yaml` on the Green.

## Phase 1: speakers and TV

Steps are in [phase-1.md](phase-1.md).

| Name | Actions, in order | Status |
|------|-------------------|--------|
| Get in the car | TV off, announce on all speakers | Written, not tested |
| Bedtime routine | Set both speaker volumes, announce on all speakers | Written, not tested |
| Wake up kids | Set child's room speaker volume, play music | Written, not tested |

## Phase 2: lights and plugs

Starts once phase 1 is working. These stay in Google Home until then.

| Name | Actions, in order | Status |
|------|-------------------|--------|
| Lizard lights on (daily 07:00) | Red light and White light on | Needs the plugs in HA |
| Lizard lights off (daily 19:00) | Red light and White light off | Needs the plugs in HA |
| Homework | TV off, Lounge 1-3 on, announce in two rooms | Needs the lights in HA |

## Differences from Google Home

- **Announcements** go through the Google Assistant SDK integration, which still has to be set up. They all use `script.announce`.
- **Wake-up music** is the Fun Kids radio station instead of "Play happy music". Fun Kids Pop Hits, the first choice, isn't listed in Radio Browser.
