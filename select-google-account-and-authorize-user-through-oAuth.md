Initially, the app will only work with Gmail because all of CryptUp current users use Gmail.

When support for Gmail is done, we will add support for Outlook or any other provider that supports SMTP/IMAP.

Google allows you to authorize access to Gmail using oAuth: http://googlecode.blogspot.com/2010/03/oauth-access-to-imapsmtp-in-gmail.html?m=1

When the app is installed, it should automatically find out list of email addresses associated with the phone. See BlueMail at https://play.google.com/store/apps/details?id=me.bluemail.mail - they have an excellent login flow. When I open the app and click Gmail, it gives me a list of email addresses to choose from. I choose one account, then I see oAuth screen, then I click "Allow" and I see my inbox right away.

That is the goal - people who use Gmail should generally not need to enter their email or password. See the screen shots from BlueMail.

See screens below (BlueMail as an example):
![](https://www.dropbox.com/s/u7fwsycy4wzei3o/Screenshot_20170424-121054.png?dl=1)
