<details><summary>What is the "local store" feature and how to enable it?</summary>

```
```
The <code>local store</code> feature enables storing the email messages in the encrypted local database, so you could view the messages offline, perform a full-text search against them and export them to EML files. See [#32](https://github.com/vladimiry/ElectronMail/issues/32) for details.

See the following images for details:
![local-store](https://user-images.githubusercontent.com/1560781/64875723-5601c980-d656-11e9-9a64-c54374874394.png)

![How to enable the local store feature](https://user-images.githubusercontent.com/1560781/51189497-382a6c00-18f1-11e9-9b9a-baa63f0c0ff4.gif)

</details>

<details><summary>What are the data/config files the app produces?</summary>

```
```
If you want to backup the app data these are only files you need to take care of (files located in the [settings folder](https://github.com/vladimiry/ElectronMail/blob/master/images/open-settings-folder.jpg)):
- `config.json` file keeps config parameters. There is no sensitive data in this file, so unencrypted.
- `settings.bin` file keeps added to the app accounts including credentials if a user decided to save them (credentials storing is not enforced). The file is encrypted with 32 bytes length key derived from the master password.
- `database.bin` file is a local database that keeps fetched emails/folders/contacts entities if the `local store` feature was enabled for at least one account. The file is encrypted with 32 bytes length key randomly generated and stored in `settings.bin`. The app by design flushes and loads to memory the `database.bin` file as a whole thing but not like encrypting only the specific columns of the database. It's of course not an optimal approach in terms of performance and resource consumption but it allows keeping the metadata hidden. You can see some details [here](https://github.com/vladimiry/ElectronMail/issues/32).
- `database-session.bin` file is being used in the same way and for the same purpose as `database.bin` but it holds the current session data only. The data from this file will be merged to the `database.bin` on the next app unlocking with the master password.
- `session.bin` file holds the session data of the email accounts. The file is used if the `Persistent Session` feature is enabled for at least one account (the feature introduced since [v4.2.0](https://github.com/vladimiry/ElectronMail/releases/tag/v4.2.0) version with the `experimental` label, [#227](https://github.com/vladimiry/ElectronMail/issues/227)). The file is encrypted with 32 bytes length key randomly generated and stored in `settings.bin`.

- `log.log` file keeps log lines. The log level by default is set to `error` (see `config.json` file).

</details>

<details><summary>How do I make specific email accounts connect to the email provider via the Tor (The Onion Router)?</summary>

```
```

This can be easily achieved for all, or for the specific email accounts since the app supports per-account the proxy configuration. See details in [this](https://github.com/vladimiry/ElectronMail/issues/113#issuecomment-529130116) message (screenshot attached to the message).
</details>

<details><summary>Why automatic login into the app doesn't work on Linux ("Keep me signed in" checkbox is disabled on the login form)?</summary>

```
```
The feature is implemented with the help of [node-keytar](https://github.com/atom/node-keytar) module and requires some [Secret Service](https://specifications.freedesktop.org/secret-service/latest/) implementation to be registered on DBus. At the moment verified as working with the app Secret Service implementations are [GNOME Keyring](https://wiki.gnome.org/Projects/GnomeKeyring) and [KeePassXC](https://keepassxc.org/) so you need to have installed and activated one of them.

If you go with KeePassXC here is how to enable the Secret Service support:
- Tools => Settings => Secret Service Integration => check the `Enable KeePassXC Freedesktop.org Secret Service Integration` checkbox.
- Database => Database Settings => select the passwords group that will be exposed.

If you prefer using GNOME Keyring just make sure it's installed (a reboot might be needed if you just have installed it). If you run ArchLinux the package name to install is `gnome-keyring`. On Ubuntu, the package is most likely installed by default.

If you still experience the issue with enabling the auto-login into the app feature on Linux consider placing a new issue [here](https://github.com/vladimiry/ElectronMail/issues/new) but first please search through the existing issues. For example, you can find some KeePassXC-related information in the [#57](https://github.com/vladimiry/ElectronMail/issues/57) issue.

</details>

<details><summary>When I run the Flatpak-based Linux package, the app only sees the "downloads" folder in the file/folder selection dialog. Why is it so?</summary>

```
```
The Flatpak container is by design configured in the way so the app sees only the "downloads" folder in the file/folder selection dialog. This is a security measure. See the respective code-line [here](https://github.com/flathub/com.github.vladimiry.ElectronMail/blob/be51b1b327789719efbb690813f7523590d3fabf/com.github.vladimiry.ElectronMail.json#L15) if interested.

</details>


<details><summary>Why the app doesn't connect to the account anymore via the custom proxy enabled for this specific account?</summary>

```
```
The action that might help is removing everything from the [settings folder](https://github.com/vladimiry/ElectronMail/blob/master/images/open-settings-folder.jpg) except for the files listed in the `What are the data/config files the app produces?` question (see the related point in the [FAQ](https://github.com/vladimiry/ElectronMail/wiki/FAQ/)). It's recommended to backup the [settings folder](https://github.com/vladimiry/ElectronMail/blob/master/images/open-settings-folder.jpg) before any manual manipulation with it.

The issue originally reported in [#395](https://github.com/vladimiry/ElectronMail/issues/395).

</details>