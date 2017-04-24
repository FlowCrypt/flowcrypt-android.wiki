The goal will be to create a very minimal e-mail client that does absolute basics, like here: https://share.proto.io/X3RMF6/

Setup (simplified):
1. [[select google account and authorize user through oAuth]]
1. [[load private key from backup]]
1. ask for pass phrase and verify that it matches the key

Inbox:
- load emails from email server using IMAP and display them
- unread messages in bold color
- clicking on message will open the message

Message:
 - figure out if this is an encrypted or plain text message
 - if encrypted, use private key and pass phrase to decrypt it
 - if plain text or html, just display it