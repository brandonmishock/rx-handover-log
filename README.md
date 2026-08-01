# rx-handover-log — audit trail for customers

Logs every decision for the customers to an append-only file, with no images, and can purge by age.

Usable as a starting point; not hardened for production.

## Run it

1. `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
2. Copy `local.properties.example` to `local.properties` and set `face.license`. Licences are issued against a machine code (see `FaceSdk.machineCode`).
3. Sync Gradle in Android Studio (JDK 17).
4. Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
5. Identify a few photos, then watch the history fill. *Purge* removes old entries.

## Before you use this for real

- [ ] Get consent and write down how long you keep each customer's face
- [ ] Measure the threshold on your own devices and lighting (the numbers here are a first guess)
- [ ] Provide a path for people the camera fails; a face check should never be the only way in
- [ ] Remove `allowBackup`-style leaks: check where the gallery and logs end up on the device
- [ ] Re-test after every SDK update, and pin the aar version you ship
- [ ] Match the legal requirement first. In many places a face match supports a pharmacist's check and does not replace it.

## Credits

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

Want the document and the face checked together? That is what [idv-agent](https://github.com/faceonlive/idv-agent) is for.
