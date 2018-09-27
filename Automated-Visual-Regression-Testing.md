## Use cases
* Check for changes before pushing new code live (compare Pantheon develop to live or multidev to live)
* See how the site renders on various browsers/devices (just screenshots, not diffs)
* Comparing local dev is possible using ngrok but not sure our need is strong.
* Comparing the same site over time is possible but not sure if our need for that is strong.
* Useful for clients that make changes themselves (like enabling a module), perhaps a periodic check.

## Needs
MH = Must Have / NTH = Nice To Have
* Sources
  * MH: Manual list of pages (kitchen sink page, unique pages)
  * NTH: Google Analytics integration (automatically test most popular pages)
  * NTH: Crawler/spider (not always a great option, slow, chance of duplicates)
* Ways to run
  * MH: Automatically with CI
    * On commit
    * On PR
    * On merge to develop (mostly for merge conflicts)
  * MH: Manually by Dev
  * NTH: Manually by PM
* Presentation
  * NTH: Difference yes/no
  * MH: Gallery with diffs (image or DOM based)
* Needs
  * MH: Different browsers
  * NTH: Different devices (emulator/simulator/real device)
    * NTH: Browserstack or SauceLabs compatibility
  * MH: Different resolutions
  * MH: Scripting option (log in, do a purchase, fill out a form, etc.)
  * MH: Exclude certain items (by css selector) from diff

## Screener.io
* GitHub PR integration
* CircleCI integration (run on commit)
* Slack integration (notification when comparison completes)
* Compare two versions of the site or one version over time.
* Included browsers: Chrome, Firefox, IE 11, Chrome mobile device emulation (not up-to-date).
* BrowserStack integration (Chrome, Firefox, Safari 11.1, IE 11, Edge 17)
* Various resolution options
* Paste in pages to compare
* Selenium scripts by page
* Recorder (chrome plugin) to create test scripts.
* Currently no real device testing (despite BrowserStack integration). They are looking into this option, I’m expecting more information on this in the next two weeks.
* Pricing: $250 a month (billed yearly) or $329 a month (billed monthly) for 10K pages a month. Any number of users/projects.
  * Added cost for BrowserStack Automate. $500 a month for unlimited, 10 concurrent devices, SauceLabs charges between $350 (2000 minutes) and $600 a month (unlimited) for 2 concurrent devices.

## Screener Questions
* How do I delete a test group?
* Is there a way to have file based config that we can have in our repo instead of just in the UI?

## Test Plan
Compare two multidevs: VR-DEV & VR-LIVE
1. checkout pantheon repo
2. git branch -d vr-dev
3. git checkout develop
4. git pull
5. git checkout -b vr-dev
6. git push
7. git branch -d vr-live
8. git checkout master
9. git pull
10. git checkout -b vr-live
11. git push
12. config-import for vr-dev
13. updb, entity-update, etc. (look at robo deploy command for details)

## Test Script
* NTH: Use CircleCI Workflows/Jobs to run things concurrently and speed up this process.
* `git clone ssh://codeserver.dev.014daaf7-265c-4d32-b8d8-bbea9e3b765a@codeserver.dev.014daaf7-265c-4d32-b8d8-bbea9e3b765a.drush.in:2222/~/repository.git feeding-america`
* `cd feeding-america`

* `git checkout vr-dev`
* `git checkout develop`
* `git branch -d vr-dev`
* `git checkout -b vr-dev`
* `git push --set-upstream origin vr-dev -f` 

* `git checkout vr-live`
* `git checkout master`
* `git branch -d vr-live`
* `git checkout -b vr-live`
* `git push --set-upstream origin vr-live -f`

* `terminus env:wake feeding-america.vr-dev`
* `terminus env:wake feeding-america.vr-live`
* `terminus env:clone-content feeding-america.live vr-dev -y`
* `terminus env:clone-content feeding-america.live vr-live -y`
* `terminus env:clear-cache feeding-america.vr-dev`
* `terminus env:clear-cache feeding-america.vr-live`

* `terminus remote:drush feeding-america.vr-dev -- config-import --partial -y`
* `terminus remote:drush feeding-america.vr-dev -- cr`
* `terminus remote:drush feeding-america.vr-dev -- entity-updates -y`
* `terminus remote:drush feeding-america.vr-dev -- updb -y`
* `terminus remote:drush feeding-america.vr-dev -- config-import -y`
* `terminus remote:drush feeding-america.vr-dev -- cr`