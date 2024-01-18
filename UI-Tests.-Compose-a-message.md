Here is a list of the covered cases:

### sending a standard message [StandardComposeGmailApiFlow](https://github.com/FlowCrypt/flowcrypt-android/blob/e67c151630c947b22bcf1a930de41a53c21e94ae/FlowCrypt/src/androidTest/java/com/flowcrypt/email/ui/gmailapi/StandardComposeGmailApiFlow.kt#L43)
- [x] sending a standard message ### Incoming Mail (IMAP) Server
- [x] sending a standard message + attachment
- [x] sending a standard message + pubkey
- [x] sending a standard `reply`
- [ ] sending a standard `replyAll`
- [x] sending standard `forward` from standard message with standard attachments(no additional attachments)
- [x] sending standard `forward` from encrypted message with encrypted attachments(no additional attachments)
- [x] sending an encrypted message
- [x] sending an encrypted message + attachment
- [x] sending an encrypted message + pubkey
- [x] sending an encrypted `reply`
- [ ] sending an encrypted `replyAll`
- [x] sending encrypted `forward` from standard message with standard attachments(no additional attachments)
- [x] sending encrypted `forward` from encrypted message with encrypted attachments(no additional attachments)
- [x] sending password-protected message + encrypted for some recipients by default method

These tests are located at [androidTest/java/com/flowcrypt/email/ui/gmailapi](https://github.com/FlowCrypt/flowcrypt-android/tree/master/FlowCrypt/src/androidTest/java/com/flowcrypt/email/ui/gmailapi)

All these tests can be run at once by executing [ComposeGmailFlowSuite](https://github.com/FlowCrypt/flowcrypt-android/blob/5e16df8c85b868e70726bea119e05614014ca30b/FlowCrypt/src/androidTest/java/com/flowcrypt/email/ui/suites/ComposeGmailFlowSuite.kt#L31)
