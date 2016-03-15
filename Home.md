#Compatibility Layer Script for iMacros
[legacy.user.js](http://binary-com.github.io/imacros/legacy.user.js) an effort to make the [new trading page of binary.com](https://www.binary.com/trading) compatible with iMacros scripts already written for its [legacy trading page](https://www.binary.com/d/trade.cgi). It's a Greasemonkey style user script that supposed to be used in the user script managers available for the browsers. 

**The current version only supports Up/Down -> Rise/Fall type of the market Random.**

Current version of this script only implements the key elements usually used by imacros scripts and **does not implement the legacy page features completely**. It is recommended to **test your imacros script with virtual money** before using the script to trade with real money to make sure your script works as expected.
For a list of supported elements click [here](https://github.com/binary-com/imacros/wiki/Supported-Elements).
##How to install or update the script
###Prerequisites
####Firefox
If you use iMacros for firefox we recommend you to get the latest version of Greasemonkey for firefox using add-on manager or from [here](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/).
####Chrome
If you use iMacros for Chrome we recommend you to get the latest version of Tampermonkey using Google Web Store or from [here](https://chrome.google.com/webstore/detail/tampermonkey/lpeahjkbempddijjinnoppjbdegiggba).
###Install or update the script
To install or update the script all you have to do is simply navigate to [legacy.user.js](http://binary-com.github.io/imacros/legacy.user.js) in your browser, and follow the prompts either from [Greasemonkey](http://wiki.greasespot.net/Greasemonkey_Manual:Installing_Scripts) or [Tampermonkey](http://tampermonkey.net/faq.php#Q102) to install the new script.
##Remove the compatibility layer
The script is loaded automatically by your favorite user script manager unless it's disabled or uninstalled.
###Disable the Script
####Greasemonkey 
Open the [Greasemonkey Menu](http://wiki.greasespot.net/Greasemonkey_Manual:Monkey_Menu) and click on *legacy*.
####Tampermonkey
Go to the Tampermonkey Menu and click on *legacy*.
###Uninstall the Script
####Greasemonkey
Go to firefox add-on manager -> User Scripts, find more info [here](http://wiki.greasespot.net/Greasemonkey_Manual:Script_Management).
####Tampermonkey
Go to Tampermonkey Menu -> Dashboard -> Installed userscripts and click on the Delete icon in the actions column in front of *legacy*.