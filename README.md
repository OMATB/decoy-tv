# Decoy TV

ESP32 "Cheap Yellow Display" gizmo that plays sound and drives an LED strip so
the house looks occupied: generated video-game sound and light at night,
internet radio by day.

## Updates

Each `releases/vX.Y.Z/` folder holds `firmware.bin` and `version.txt`.
Pushing a new folder makes a **draft** release automatically. Boards never see
drafts. Publishing the draft (and marking it Latest) makes it available; the
board checks at every start-up and installs it if it is newer than what it runs.
