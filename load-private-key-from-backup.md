CryptUp users often have a backup of their private key stored in inbox. The backup is protected with their pass phrase.

To keep things simple in the beginning, the Android app will not be creating new private keys for users. It will only be able to restore them from backups. Later, we will improve this and implement the rest.

To find the backup, you have to query email server through [[smtp/imap]] and look for an email with the following filters:
 - from: account email address
 - to: account email address
 - subject: `Your CryptUp Backup` or `Your CryptFlow Backup`
 - has attachment

There may be more than one such emails.

Each email will have an attachment with a `.key` extension. Load the contents of that attachment - that is the ascii armored private key.

If there are 5 backup emails, load all five.

Get a pass phrase from the user. Using [[JavaScript functions and specs]], normalize each key and then attempt to decrypt each key with that pass phrase (todo: I will add more details later). If successfully decrypted, save it in a secure place. More then one keys may match the pass phrase, in which case save all that match.

We have to reasearch and figure out what is the best way to store secrets in Android, one good resource is here: http://stackoverflow.com/questions/22810521/using-android-security-keychain

Private key storage should be a list of some sort - users may have more than one private key. The first key will be called a "primary key" (more about that later).

If the pass phrase doesn't match any of the backups, ask user to try again until it matches at least one.