# IPA on Windows

An open-source research project exploring whether selected iOS apps can run on Windows from user-provided `.ipa` files.

> **Status: concept stage.** This repository does not currently run iOS apps. Broad iOS app compatibility on Windows is a large systems project, and this README describes a research direction rather than a working emulator or compatibility layer.

## Goal

Investigate a lawful, transparent path for running apps that their owners are authorized to use, while reporting clearly which apps and features do or do not work. Start with understanding and safely inspecting an IPA package, then evaluate what runtime pieces would be needed for a small, controlled proof of concept.

An IPA is an iOS app package, not a Windows executable. Apps depend on Apple operating-system frameworks, signing, device services, and hardware features. Apple documents its iOS Simulator as part of Xcode on macOS; this project does not claim that Simulator or Apple's private frameworks run on Windows. See [Apple's Xcode system requirements](https://developer.apple.com/xcode/system-requirements/) and [Simulator documentation](https://developer.apple.com/documentation/safari-developer-tools/installing-xcode-and-simulators).

## Initial milestones

1. Document the IPA file format and identify app metadata without modifying or redistributing the app.
2. Build a Windows package-inspection prototype for user-selected files.
3. Define a tiny, independently authored demo app and a compatibility test plan.
4. Research an original compatibility runtime for that demo, documenting unsupported APIs and security boundaries.
5. Publish measured compatibility results before making claims about running third-party apps.

## Scope and safety

- No bundled or redistributed commercial apps, app-store downloads, signing keys, certificates, or user data.
- No DRM, signature, license, or device-security bypasses.
- Use only apps and files you own or are authorized to test, and follow their licenses and applicable law.
- Treat untrusted IPA files as potentially unsafe; inspection tools should avoid executing their contents.
- This project is independent and is not affiliated with Apple.

## Contributions

Early contributions can help with format research, threat modeling, Windows tooling, and a reproducible test plan. Please open an issue before proposing a runtime design or making compatibility claims.

## License

No license has been selected yet. Until one is added, default copyright rules apply and reuse is not granted. A license should be chosen before accepting substantial contributions.
