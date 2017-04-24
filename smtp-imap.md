once you [[select google account and authorize user through oAuth]], you will need to use IMAP to retrieve users email and SMTP to send email

SMTP and IMAP heavily rely on MIME formatting. I do a lot of work with MIME in JavaScript and I will create convenient functions for you that I'll list in [[JavaScript functions and specs]] to encode and decode MIME messages.

Basic functionality that we need to implement (on model/API level) is:
* IMAP: get list of email messages in inbox (not `Archived`)
* IMAP: get list of sent messages
* IMAP: get list of messages based on some criteria such as `Subject`, `From`, `To`, `Date` and so on (will specify later)
* IMAP: retrieve a specific message (without attachments)
* IMAP: retrieve attachments for a specific message (I don't know how IMAP works but I hope it can be done separately)
* IMAP: move message to trash
* IMAP: archive a message
* SMTP: send an email. For this, you will be using [[JavaScript functions and specs]] to encode a message in MIME format


