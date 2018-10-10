- [ ] Disable frontpage view so we don't have a page at /node and rss.xml.
- [ ] Disable taxonomy_term view so we don't have a page at /taxonomy/term/% and /taxonomy/term/%/feed.
- [ ] Disable /contact if we don't have a need for it.
- [ ] If we don't use a third-party email service, add SPF record: https://pantheon.io/docs/email/#are-there-spf-records-for-pantheons-local-mta-postfix
- [ ] Set custom 404
- [ ] Turn off cron (Pantheon has its own cron agent)
- [ ] Change site email to client one.
- [ ] Add image_style_warmer to pre-generate all images for all image styles

* Security
- [ ] enable and configure hsts (HTTP Strict Transport Security) module https://pantheon.io/docs/hsts/

* To be decided
- [ ] enable and configure two factor authentication?

## Links
* https://github.com/thinkshout/odfw/issues/344
* https://docs.google.com/spreadsheets/d/1F9y9EsZt4NKmoukFXMSGpyS85q9PQATDLXlX7nDvjzc/edit#gid=1635774189
* https://docs.google.com/spreadsheets/d/1p-Bq29Kyo2I7txuc-US4pFIJlKAwWAfVAWcI9d1zLDI/edit?usp=sharing
* https://docs.google.com/spreadsheets/d/1VCRvnUP83D6ehqoCnOM4P-VFSChWca22q0Xrm_7Kwyc/edit?ts=5a69175d#gid=0
* https://github.com/thinkshout/calc/issues/171
* https://github.com/thinkshout/wfw/issues/341
* https://drive.google.com/drive/u/1/folders/120f82N159CUpmbCtej9bScckFKdDaV60

1. Launch steps
2. Spec sheet
3. Standard tickets (content type creation, block creation view creation, paragraph creation, etc.)
4. Project setup
5. Budget sheet (can we use spec sheet as source?)
6. Migration plan https://docs.google.com/document/d/1l2Qd-8ERqUC032hlua5npiCrLgfw9Dy3pFp0Bkl6FDo/edit#
 * Strategy has own version, can we combine (use ours)?
7. Include visual regression into ticket (add everything you build onto a kitchen sink page). That page can also be used for QA.
8. Wordpress vs Drupal documentation? Can we combine somehow?
