# MacOS-Test

Where Flexi-Note's iPhone and iPad app is built and tried out, away from the app's own repository.
The app's source stays in `Flexi-Note/Flexi-Note-Application`; this repository holds the workflow
that builds it on GitHub's Apple silicon Mac and what each run left behind.

## Running it

Actions > iOS > Run workflow. Choose the branch or commit of the app to build, whether to run it
in the simulators for pictures (on by default), and whether to also build an unsigned `.ipa` for
a real device (off by default).

Each run commits a folder `runs/<run number>-<app commit>/` here with:

- `*-library.png` — the app as it opened in the iPad Pro and iPhone Pro simulators
- `*-note.png` — the same, started with `--open-new-note`: a fresh note in the editor
- `*-log.txt` — the app's own log from each simulator
- `xcodebuild-*.log` — the full build output, where compile errors are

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
