# MacOS-Test

Where Flexi-Note's iPhone and iPad app is built and tried out, away from the app's own repository.
The app's source stays in `Flexi-Note/Flexi-Note-Application`; this repository holds the workflow
that builds it on GitHub's Apple silicon Mac and what each run left behind.

## Running it

Actions > iOS > Run workflow. Choose the branch or commit of the app to build, whether to run it
in the simulators for pictures (on by default), and whether to also build an unsigned `.ipa` for
a real device (off by default).

Each run commits a folder `runs/<run number>-<app commit>/` here with:

- `<device>-<ipad|iphone>-<number>-<screen>.png` — the screens, photographed by the app's UI
  tests (`iosApp/FlexiNoteUITests` in the app repository) as they walk through it on an iPad Pro
  and an iPhone Pro: the library, the side list, the settings, a new note, writing, text, a
  graph, the pages, the paper, the AI, the trash, dark
- `<device>-tests.json` — which tests passed and failed on that device
- `<device>-<ipad|iphone>-tree-line<N>.txt` — the screen's element tree, written when the test at
  that line of FlexiNoteUITests.swift did not find what it looked for
- `<device>-log.txt` — the app's own log from that simulator
- `xcodebuild-*.log` — the full build and test output, where compile errors and failures are

The `.ipa`, when asked for, is an artifact of the run (Actions > the run > Artifacts). It is not
signed: sign and install it with Sideloadly or AltStore and your own Apple ID.

## How it reaches the app's source

A read-only deploy key on `Flexi-Note-Application`, kept here as the `APP_DEPLOY_KEY` secret. The
translations submodule is not fetched: only the Android app reads it.

## Why GitHub's Mac

Kotlin 2.5 builds Apple targets only on Apple silicon, and the Compose runtime and Room ship no
library for the simulator of an Intel Mac. This repository is public so that the Mac's minutes
are free without limit; what each run leaves behind is therefore public too, which is why the
device build is off unless asked for. The workflow runs only when started by hand.
