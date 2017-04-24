CryptUp account API. Registrations, upgrades/payments, subscriptions, sending certain types of emails, uploading certain types of attachments (all encrypted end-to-end).

I will explain details later as needed.

```
API documentation

API status (api.cryptup.io)
 * GET /, response 200: {"alive": True}

API calls:
 * POST /link/me 			# Get public account info based on alias
 * POST /link/message 			# Get URL of message data based on short
 * POST /account/subscribe 			# Subscribe to a premium account
 * POST /account/login 			# Log in or Register a new account
 * POST /message/confirm_files 			# Confirm submission of files to s3
 * POST /message/upload 			# Store a message if it cannot be sent through email provider
 * POST /message/token 			# Get a token that recipients can use to reply on the web
 * POST /message/contact 			# Send a message back to account owner through contact page
 * POST /message/reply 			# Reply to a message from the web client
 * POST /message/prototype 			# Send a message back to account owner through contact page
 * POST /message/presign_files 			# Get pre-signed approvals to POST attachments onto s3 bucket
 * POST /help/uninstall 			# User just uninstalled a client app
 * POST /help/feedback 			# Send feedback to devs
 * POST /help/error 			# Client error reporting
 * POST /update/firefox 			# Firefox plugin update manifest


###############   LINK function calls   ##################


POST /link/me  {
	"alias" (<type 'str'>)  # short id of the message
}, response(200): {
	"profile" (<type 'dict'>, None)  # profile info if found
}


POST /link/message  {
	"short" (<type 'str'>)  # short id of the message
}, response(200): {
	"url" (<type 'str'>, None)  # url of the message, or None if not found
	"repliable" (True, False, None)  # this message may be available for a reply
}



###############   ACCOUNT function calls   ##################


POST /account/subscribe (auth required) {
	"product" (<type 'str'>)  # product to subscribe to
	[voluntary] "method" (trial, stripe)  # method of payment
	[voluntary] "source" (<type 'str'>, None)  # source of payment, eg elements token for Stripe payments
}, response(200): {
	"subscription" (<type 'dict'>)  # subscription status
	[voluntary] "error" (<type 'str'>)  # Encountered error if any
}


POST /account/login  {
	"account" (<type 'str'>)  # owner email
	"uuid" (<type 'str'>)  # uuid for authentication
	"token" (<type 'str'>, None)  # token to verify account-uuid pair
}, response(200): {
	[voluntary] "registered" (True, False)  # Account registered
	[voluntary] "verified" (True, False)  # uuid verifiedd
	[voluntary] "subscription" (<type 'dict'>, None)  # subscription status
	[voluntary] "error" (<type 'str'>)  # additional text for the user
}



###############   MESSAGE function calls   ##################


POST /message/confirm_files (auth required) {
	"identifiers" (<type 'list'>)  # file identifiers to confirm as uploaded
}, response(200): {
	[voluntary] "confirmed" (<type 'list'>)  # list of confirmed ids
	[voluntary] "error" (<type 'str'>)  # Encountered error if any
}


POST /message/upload  {
	"content" (<type 'object'>)  # encrypted message to store
	[voluntary] "type" (<type 'str'>)  # DEPRECATING - mime type of the file
	[voluntary] "role" (message)  # DEPRECATING - role for this file
}, response(200): {
	[voluntary] "short" (<type 'str'>, None)  # Message short id
	[voluntary] "url" (<type 'str'>)  # Data url location
	[voluntary] "error" (<type 'str'>, <type 'dict'>)  # Encountered error if any
}


POST /message/token (auth required) {
}, response(200): {
	[voluntary] "token" (<type 'str'>)  # new message token
	[voluntary] "error" (<type 'str'>)  # encountered error if any
}


POST /message/contact (auth required) {
	"message" (<type 'str'>)  # encrypted message
	"sender" (<type 'str'>)  # sender (user of the web app profile page contact form)
}, response(200): {
	"sent" (True, False)  # successfully sent message
	[voluntary] "error" (<type 'str'>)  # Encountered error if any
}


POST /message/reply  {
	"short" (<type 'str'>)  # original message short id
	"token" (<type 'str'>)  # message token
	"message" (<type 'str'>)  # encrypted message
	"subject" (<type 'str'>)  # subject of sent email
	"from" (<type 'str'>)  # sender (user of the web app)
	"to" (<type 'str'>)  # recipient (CryptUp user and the sender of the original message)
}, response(200): {
	"sent" (True, False)  # successfully sent message
	[voluntary] "error" (<type 'str'>)  # Encountered error if any
}


POST /message/prototype (auth required) {
	"message" (<type 'str'>)  # encrypted message
	"to" (<type 'str'>)  # recipient
}, response(200): {
	"sent" (True, False)  # successfully sent message
	[voluntary] "error" (<type 'str'>)  # Encountered error if any
}


POST /message/presign_files (auth required) {
	"lengths" (<type 'list'>)  # list of sizes of attachments to presign
}, response(200): {
	[voluntary] "approvals" (<type 'list'>)  # List of dicts with approval data
	[voluntary] "error" (<type 'str'>)  # Encountered error if any
}



###############   HELP function calls   ##################


POST /help/uninstall  {
	"email" (<type 'str'>)  # user email
	"client" (chrome)  # user client name
	"metrics" (<type 'dict'>)  # usage counts
}, response(200): {
	"saved" (True, False)  # successfully saved
}


POST /help/feedback  {
	"email" (<type 'str'>)  # user email
	"message" (<type 'str'>)  # user feedback message text
}, response(200): {
	"sent" (True, False)  # True if message was sent successfully
	"text" (<type 'str'>)  # User friendly success or error text
}


POST /help/error  {
	"name" (<type 'str'>)  # Exception name
	"message" (<type 'str'>)  # Exception message
	"url" (<type 'str'>)  # Error url
	"line" (<type 'int'>)  # Error line
	"col" (<type 'int'>)  # Error line col
	"trace" (<type 'str'>)  # Stack trace text
	"version" (<type 'str'>)  # cryptup version
	"environment" (<type 'str'>)  # prod/dev/unknown
}, response(200): {
	"saved" (True, False)  # True if error saved successfully
}



###############   UPDATE function calls   ##################


POST /update/firefox  {
}, response(200): {
	"addons" (<type 'dict'>)  # list of supported addon manifests
}

```