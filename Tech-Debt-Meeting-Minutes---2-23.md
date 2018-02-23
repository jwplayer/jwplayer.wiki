# Agenda
* https://github.com/cpojer/js-codemod && https://github.com/jwplayer/jwplayer/issues/2740
* Underscore - again


* Native replacement
* Watch out for safety methods
* Modularization
* https://jwplayer.atlassian.net/browse/JW8-1128
* Hussam


* Ads Improvements : https://jwplayer.atlassian.net/browse/ADS-1011
* Mark & Jong


* Tech debt process
* When to update packages during the release cycle?
* Update-All script in Commercial which bumps all packages across projects to latest
* ROB?


* JWPlayer-Full & Monorepos
* Investigation needed
* John & John


* Headless Chrome rollout
* In related now
* Merge in PRs for OS & Commercial
* What other projects don't have these changes (and should have them)?


* DOM Utils cleanup
* Classlist: https://github.com/jwplayer/jwplayer/issues/2712
* Blocked by PhantomJS
* Have to function exactly the same within version 8
* Can optimize to avoid repaints
* JohnK && Karim


* UC Browser Detection https://github.com/jwplayer/jwplayer/issues/2696
* Watch out for feature gating where UC is actually supported (now that it won't be counted as Chrome)
* Let's actually test how the player works on UC
* How much do we care about supporting it? What's the goal of detecting it?
* Alex && maybe QA


* Support LESS 3
* Blocks upgrading packages to latest


* Upgrade to Webpack 4
* Still in beta - PoC or investigate
* John, Karim, Jong

* Stop using NPM entirely - Yarn only
* Still need to use it for versioning, unless we write our own script
* A bit more investigation needed for use during the release process
* Everyone!

* Api.js file for Related
** Hussam & Karim

h2. New Danger Rules
* Maybe some of these are better as prehooks
* Don't commit bin files (fail)
* JSDoc
* Always commit yarn.lock and package-lock.json when updating deps





