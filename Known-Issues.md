# Known Issues

The following are some known bugs with installation and usage, and how to circumvent them:

## Previous Vencord Installation

If you previously installed vencord using the [Official Vencord Installer](https://vencord.dev/), Key Intercept will not work. This is due to the fact that Key Intercept is a non-official plugin, thus Vencord does not natively support it. Those of you who are more skilled at reading a terminal will likely notice that the Key Intercept Installer actually clones something from GitHub on installation, this is the [developers version of Vencord](https://github.com/Vendicated/Vencord). This version supports custom plugins and allows us to use these.

### How to fix

If you have previously installed the official Vencord version before using Key Intercept, you simply need to use the Vencord Installer to **uninstall Vencord**, then delete the folder at `C:/Users/<your user>/Vencord` (if it doesnt exist then thats fine). Now run the Key Intercept Installer and you should have no issues.

> The settings for Vencord are not deleted when you uninstall Vencord, therefore they *should* be maintained when you reinstall using the Key Intercept Installer.
