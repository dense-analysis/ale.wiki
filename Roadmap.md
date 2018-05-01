This page explains what's coming for each version of ALE, and why things are being done, in brief.

## Version 1.9.0

* Better LSP support by implementing some easy features. Getting ALE closer to getting all the green check marks in this table here: https://langserver.org/#implementations-client
* Deprecation of all older functionality which slows down ALE in some places, or where things just aren't in use any more.
* Various smaller tweaks to make everything better.

## Version 2.0.0

* Removing support for NeoVim versions lower than 0.2.0, so ALE can finally start using closures and lambdas in the codebase where they make things easier.
* Better all-around LSP support.
* Investigate integrating with an external LSP plugin. Could happen, could not happen. A new plugin could be made.
* Try to integrate completion with deoplete.
* Add a manual completion keybind for people who don't want autocomplete.
* Do way more to make linting C/C++ projects work better by default.