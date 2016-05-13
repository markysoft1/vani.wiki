# JQuery Usage

If jQuery is already available in the testing web page, *Vani* will used that version. But if this is not the case, the framework will inject its own jQuery-script (v2.2.1). 

Additionally, it extends available jQuery with a [regex-selector](http://james.padolsey.com/javascript/regex-selector-for-jquery/).

## Drawbacks
You should be careful if you mix selenium's locators and the jQuery one, because the jQuery one works differently. Therefore it could be happend that you get problems when mixing in complex constellation. 