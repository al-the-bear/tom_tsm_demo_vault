# The demo vault of Tom Secrets Manager

This repository holds the public demo vaults of
[Tom Secrets Manager](https://enterprise-flutter.dev), a password manager and
secrets service on KDBX vaults kept in private GitHub repositories:
`primary.kdbx` and, in `demos/`, the demo vault each person who tried the app
got of their own.

**Their master password is public: `tom-secrets-demo`.** Anything stored in
them can be read by anyone. They hold demo data only; never store a real
secret in them.

## Trying it

In the app, the first start offers **Try the demo vault** (the desktop's
First run, the phone's setup). One click or tap writes a new demo vault of
your own into `demos/`, fills in its place and the master password, opens it
and shows the banner "Demo vault: anything you store here is public". Browse,
edit, add and delete entries: every change is saved here as a commit, as it
would be in your own vault repository. **Reset the demo vault** in the
banner puts the demo entries back.

The vault is an ordinary KDBX 4 file: KeePass, KeePassXC and other KDBX
apps open it with the same password.

## How the app writes here

`primary.kdbx` carries the GitHub token the demo vaults are saved with, in
its hidden group `.tom-secrets/demo`: a fine-grained token for this
repository alone (contents read and write). The app reads that file without
a token, opens it with the public password, takes the token from it, writes
your demo vault with it and saves with it. Anyone can do the same, so any
demo vault may be changed or removed by someone else, and this repository is
cleaned from time to time; a device that opened a demo vault records its
device name in it.

## Resetting it

`primary.kdbx` is written by `tom_secrets_desktop/tool/demo_vault.dart` of
[`al-the-bear/tom_app_secrets_manager`](https://github.com/al-the-bear/tom_app_secrets_manager)
and committed here as an ordinary commit.
