# Decoy TV

ESP32 "Cheap Yellow Display" gizmo that plays sound and drives an LED strip so
the house looks occupied: generated video-game sound and light at night,
internet radio by day.

## Updates

Each `releases/vX.Y.Z/` folder holds `firmware.bin` and `version.txt`.
Pushing a new folder publishes it automatically as the Latest release. The
board checks at every start-up (or on the phone page's Update button) and
installs it if it is newer than what it runs. A new version that fails within
60 s of starting is rolled back.
