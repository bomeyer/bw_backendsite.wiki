# Backendsite for TYPO3

Shows a page in the backend. This can be a page of your page tree or an arbitrary
URL. You can create your own
portal site and make it the starting module of your TYPO3 installation. You can
add all available TYPO3 plugins (like News, Forums, Downloads) to enhance your
editor's experience and let editors add pages and content on their own. 

> You already got a CMS, why not use it for the backend?

Create a page tree or use an external site (a wiki, maybe?):

![Create a nice pagetree for your backend users](https://github.com/bomeyer/bw_backendsite/blob/master/Documentation/Images/AdministratorManual/backend-site.png?raw=true)

Set Backendsite as start module to greet your users with your portal page:

![Module under user menu](https://github.com/bomeyer/bw_backendsite/blob/master/Documentation/Images/UserManual/user-bw_backendsite.png?raw=true)

## Administrators

Install the extension and set the parameter pageID in the extension's settings to either a page id or an URL (starting with http:// or https://).

You may override this setting with userTS like so: `plugin.tx_bwbackendsite.pageID`.