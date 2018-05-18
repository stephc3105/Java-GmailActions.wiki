**base**

`FrameworkSetup`: *Sets up the browser path and creates the instance of ChromeDriver. Navigates to the Gmail home page and clicks the Sign In link. Quits the browser after the test runs.*

`GmailLogin`: *Logs in to Gmail account.*

**helpers**

`ComposeEmailHelper`: *Helper methods for composing an email*

`DeleteEmailHelper`: *Helper methods for deleting an email*

`MoveEmailHelper`: *Helper methods for moving an email into a new folder*

`SearchEmailHelper`: *Helper methods for searching email inbox for text*

**maps**

`ComposeEmailMap`: *WebElements used for composing an email*

`DeleteEmailMap`: *WebElements used for deleting an email*

`GmailAboutPageMap`: *WebElements on the Gmail About page*

`GmailInboxMap`: *WebElements used in the Gmail Inbox*

`GmailLoginMap`: *WebElements used for logging into Gmail*

`MoveEmailMap`: *WebElements used for moving an email*

`SearchEmailMap`: *WebElements used for searching the email inbox for text*

**scripts**

`gmailActions`: *contains the gmailActions test*