#Debugging
If you faced an unexpected behavior please consider following these steps:
* Check if you are logged in and you can buy a contract without a problem using the new trading page.
* The script currently supports the random market only so please do not use it for other markets.
* The new trading page purchase takes a little longer than the legacy page, therefore you probably need to adjust the delays in your script.
* In most cases you can run the [unit tests](https://github.com/binary-com/imacros/wiki/Unit-Testing) to find out what gone wrong.
    * Getting a *FAILED* result indicates a bug
* Sometimes clearing your recent browsing data fixes the issue. ([chrome](https://support.google.com/chrome/answer/95582?hl=en), [firefox](https://support.mozilla.org/en-US/kb/delete-browsing-search-download-history-firefox))
