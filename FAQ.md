### What is the `local store` feature and how to enable it?

The <code>local store</code> feature enables storing the email messages in the encrypted local database, so you could view the messages offline, perform a full-text search against them and export them to EML files.

See the following images for details:
![How to enabled the local store feature](https://user-images.githubusercontent.com/1560781/51189497-382a6c00-18f1-11e9-9b9a-baa63f0c0ff4.gif)

![local-store](https://user-images.githubusercontent.com/1560781/64875723-5601c980-d656-11e9-9a64-c54374874394.png)

## What are the data/config files the app produces?

If you want to backup the app data these are only files you need to take care of (files localed in the [settings folder](https://github.com/vladimiry/ElectronMail/blob/master/images/open-settings-folder.jpg)):
- `config.json` file keeps config parameters. There is no sensitive data in this file, so unencrypted.
- `settings.bin` file keeps added to the app accounts including credentials if a user decided to save them (credentials storing is not enforced). The file is encrypted with 32 bytes length key derived from the master password.
- `database.bin` file is a local database that keeps fetched emails/folders/contacts entities if the `local store` feature was enabled for at least one account. The file is encrypted with 32 bytes length key randomly generated and stored in `settings.bin`. The app by design flushes and loads to memory the `database.bin` file as a whole thing but not like encrypting only the specific columns of the database. It's of course not an optimal approach in terms of performance and resource consumption but it allows keeping the metadata hidden. You can see some details [here](https://github.com/vladimiry/ElectronMail/issues/32).
- `database-session.bin` file is being used in the same way and for the same purpose as `database.bin` but it holds the current session data only. The data from this file will be merged to the `database.bin` on the next app unlocking with the master password.
- `log.log` file keeps log lines. The log level by default is set to `error` (see `config.json` file).
