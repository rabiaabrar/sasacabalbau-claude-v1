# Phase 1 checklist

Get in the car, Bedtime routine and Wake up kids. Leave the Google versions on until each one is tested.

## 1. Back up
- [x] In HA: **Settings > System > Backups**, and make a full backup.
- [x] Save the backup encryption key in `home-assistant/backup-key.yaml` on the PC (git ignores it), and keep a second copy somewhere else.

## 2. Set up Google announcements
Home Assistant signs in to Google through a Google Cloud (GCP) project. We used Google's **Personal mode**, which the Home Assistant instructions don't mention.

- [x] Create the project and OAuth client in [Personal mode](https://support.google.com/cloud/answer/15549945), signed in with the same Google account as Google Home. The client type is Web application, and the redirect URI is `https://my.home-assistant.io/redirect/oauth`.
- [x] Enable the Google Assistant API in that project. If it is off, HA says "Failed to send command".
- [x] Add the [Google Assistant SDK integration](https://www.home-assistant.io/integrations/google_assistant_sdk/) in HA, and enter the client ID and secret there. They don't go in this repo or in `secrets.yaml`.
- [x] Test: **Developer tools > Actions**, choose `notify.google_assistant_sdk`, and send the message "Testing". Both speakers should say it.

What Personal mode means, according to Google:
- Skip the consent screen audience and **Publish app** steps in the HA instructions. They are for "External" projects.
- The sign-in doesn't have the 7-day expiry that External projects have while in "Testing".
- Only the Google account that created the project can sign in. Any other account gets a `client_user_mismatch` error.
- It can't be changed to External or Internal later. That would need a new project.

## 3. Add the private settings
- [ ] Using the File editor add-on, paste the contents of `home-assistant/secrets.yaml` from the PC (git ignores it) below what is already in `/config/secrets.yaml`. To start from scratch, copy `secrets.example.yaml`.

## 4. Get the files onto the Green
This needs the files merged to `main` on GitHub.
- [ ] In the Terminal & SSH add-on, run:

      cd /config
      git clone https://github.com/rabiaabrar/sasacabalbau-claude-v1 sasacabalbau

- [ ] Add these lines to `/config/configuration.yaml`, keeping the existing `automation:` and `script:` lines:

      automation yaml: !include_dir_merge_list sasacabalbau/home-assistant/automations/
      script yaml: !include_dir_merge_named sasacabalbau/home-assistant/scripts/

- [ ] **Developer tools > YAML > Check configuration**. Restart only if it passes.
- [ ] Straight after the restart, switch the three automations off in **Settings > Automations**, so they don't run alongside Google's.

## 5. Test and switch over, one at a time
Order: Get in the car, Bedtime routine, Wake up kids.
- [ ] Open the automation's three-dot menu and choose **Run actions**. Check the TV, volumes, message or music.
- [ ] Switch the HA version on and make the Google version inactive.
- [ ] Check that it runs by itself at its next scheduled time.

Keep the inactive Google versions for two weeks. To go back, switch the HA version off and the Google one on.
