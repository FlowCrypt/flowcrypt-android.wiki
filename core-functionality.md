The goal will be to create a very minimal e-mail client that does absolute basics, like here: https://share.proto.io/X3RMF6/

Setup (simplified):
1. [[select google account and authorize user through oAuth]]
2. [[load private key from backup]] and verify it with user entered pass phrase

Inbox:
- load emails from email server using IMAP and display them
- unread (new) messages in bold text
- clicking on message will open the message and mark it as read

Message:
 - figure out if this is an encrypted or plain text message
 - if encrypted, use private key and pass phrase to decrypt it
 - if plain text or html, just display it