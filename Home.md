This is a tune up version of Closure Compiler. Its main purpose is to introduce small fixes/features to the main branch. It's a private project but if you wish to contribute - you're welcome. All fixes and features are to be stated here.

Fixes:
* Added UTF-8 encoding to all java targets. Wihtout this argument build may fail on Windows platform.

Features:
* `--warnings_whitelist_file` is now working exactly as it's described in the help: it allows suppressing warnings in a file at the specified line.
 * Line format is: `<file-name>:<line-number>  <warning-description>`. Pay attention there are exactly *two* spaces between line number and the text.
 * Error text must not have level specification (ERROR or WARNING). I.e. when compiler spits `ERROR - could not determine the type of this expression` the text in the whitelist file should be just `could not determine the type of this expression`.
 * File name is exactly as it was passed to the compiler. I.e. if you run compiler with flag `--js=..\..\js\myfile.js` then file name must be `..\..\js\myfile.js`.