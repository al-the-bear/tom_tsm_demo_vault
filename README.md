# The demo vault of Tom Secrets Manager

This repository holds `primary.kdbx`, the public demo vault of
[Tom Secrets Manager](https://enterprise-flutter.dev), a password manager and
secrets service on KDBX vaults kept in private GitHub repositories.

**Its master password is public: `tom-secrets-demo`.** Anything stored in
this vault can be read by anyone. It holds demo data only; never store a real
secret in it.

## Trying it

In the app, the first start offers **Try the demo vault** (the desktop's
First run, the phone's setup). One click or tap fills in this repository and
the master password, opens the vault and shows the banner "Demo vault:
anything you store here is public". Browse, edit, add and delete entries:
every change is saved here as a commit, as it would be in your own vault
repository.

The vault is an ordinary KDBX 4 file: KeePass, KeePassXC and other KDBX
apps open it with the same password.

## How the app writes here

The vault carries the GitHub token it is saved with, in its hidden group
`.tom-secrets/demo`: a fine-grained token for this repository alone (contents
read and write). The app reads the file without a token, opens it with the
public password, takes the token from it and saves with it. Anyone can do the
same, so this repository is reset from time to time; a device that opened the
demo records its device name in the vault.

## Resetting it

The vault is written by `tom_secrets_desktop/tool/demo_vault.dart` of
[`al-the-bear/tom_app_secrets_manager`](https://github.com/al-the-bear/tom_app_secrets_manager)
and committed here as an ordinary commit.
