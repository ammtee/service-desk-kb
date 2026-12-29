# KB-008: Teams microphone, speaker or camera not working

| | |
|---|---|
| Applies to | New Microsoft Teams on Windows |
| Category | Software |
| Default priority | P3 (P2 if the user has a meeting in the next 15 minutes) |

## Quick fixes, in order

1. In Teams: Settings, Devices. Pick the right microphone, speaker and camera, and use "Make a test call".
2. Windows: Settings, Privacy & security, Camera and Microphone. Both must be on, including "Let desktop apps access".
3. Unplug and replug the headset. Try a different USB port, not a hub.
4. Close any other app using the camera (Zoom, the Camera app, browser tabs).
5. Teams still misbehaving: run `Clear-TeamsCache.ps1` as the user.
6. Device Manager: any yellow warning on the camera or audio device? Update or reinstall the driver.

## Escalate if

It doesn't work in any app (hardware fault, raise a replacement request) or the driver install is blocked by policy.
