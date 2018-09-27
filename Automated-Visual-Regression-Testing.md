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
1. `git clone ssh://codeserver.dev.014daaf7-265c-4d32-b8d8-bbea9e3b765a@codeserver.dev.014daaf7-265c-4d32-b8d8-bbea9e3b765a.drush.in:2222/~/repository.git feeding-america`
2. `cd feeding-america`

3. `git checkout vr-dev`
4. ~~`git pull`~~
5. `git checkout develop`
6. `git branch -d vr-dev`
7. `git checkout -b vr-dev`
8. `git push --set-upstream origin vr-dev -f` 

9. `git checkout vr-live`
10. `git checkout master`
11. `git branch -d vr-live`
12. `git checkout -b vr-live`
13. `git push --set-upstream origin vr-live -f`

terminus env:wake feeding-america.vr-dev
terminus env:wake feeding-america.vr-live
terminus env:clone-content campaign-legal-center.live vr-dev -y
terminus env:clone-content campaign-legal-center.live vr-live -y
terminus env:clear-cache feeding-america.vr-dev
terminus env:clear-cache feeding-america.vr-live

14. `terminus remote:drush feeding-america.vr-dev -- config-import --partial -y`
15. `terminus remote:drush feeding-america.vr-dev -- cr`
16. `terminus remote:drush feeding-america.vr-dev -- entity-updates -y`
17. `terminus remote:drush feeding-america.vr-dev -- updb -y`
18. `terminus remote:drush feeding-america.vr-dev -- config-import -y`
19. `terminus remote:drush feeding-america.vr-dev -- cr`

* Do I really want this for live? I don't think I do. Cache clear should suffice.
20. `terminus remote:drush feeding-america.vr-live -- config-import --partial -y`
21. `terminus remote:drush feeding-america.vr-live -- cr`
22. `terminus remote:drush feeding-america.vr-live -- entity-updates -y`
23. `terminus remote:drush feeding-america.vr-live -- updb -y`
24. `terminus remote:drush feeding-america.vr-live -- config-import -y`
25. `terminus remote:drush feeding-america.vr-live -- cr`