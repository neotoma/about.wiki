When we sync data from source social networks into user storage (e.g. Dropbox), we need to store it so that it's usable by both computers and humans for the use cases we care about. Here are some proposals for those format(s).

Use cases:
  * [Online backup](#online-backup)
  * [Republish elsewhere](#republish-elsewhere)
  * [Analytics](#analytics)
  * ...


### Online backup

Human-readable, nicely formatted. Interlinked and easy to navigate between related items. Ideally also render media attachments (images, video).

**Proposal: HTML with source-specific styling.**

Alternatives:
  * HTML with standardized, source-independent styling
  * Plain text
  * Spreadsheet, e.g. Zoho, Excel, Google Docs
  * Styled spreadsheet, e.g. Ning, Salesforce
  * Screenshot images
  * Other proprietary

Formatting: source-specific or generic? Generic is consistent across source types. Source-specific is familiar, builds trust (ie looks like we "got it right"), and might be easier to do.

Source-specific styles can be full desktop/web experience, embedded, or archive.

Implementation detail: can't store and serve multi-file site (HTML, CSS, images, etc) on Dropbox since it doesn't support long-lived URLs to raw files. Maybe not others either? One workaround is embedded images (e.g. w/CDATA). Definitely not ideal. Obviously not a problem on local HDD though. Maybe just require Dropbox client to d/l to hard drive for full experience?


### Republish elsewhere

Machine-readable full data. Needs conversion but no data loss.

**Proposal: [ActivityStreams](http://activitystrea.ms/).**

Alternatives:
  * [Atom](http://atomenabled.org/)
  * Source-specific API data, all JSON. Facebook is [Graph API](https://developers.facebook.com/docs/reference/api/), Twitter is [JSON tweet objects](https://dev.twitter.com/docs/api/1.1/get/statuses/show/%3Aid) and entities. G+ is [extended ActivityStreams](https://developers.google.com/+/api/latest/activities#resource).
  * Our own proprietary structured format, maybe in our own database schema.
  * ...?

UI: Need sync status dashboard similar to the one for synching from sources to storage. Otherwise rendering is live in destination, so no need for our own format.


### Analytics

Source data is same machine-readable format for republishing elsewhere. Final destination is database and/or data warehouse. Trivially shardable by user, no aggregation or joins across users, so simple (eventually sharded) MySQL may be fine.

UI: lots of personal analytics examples. Investigate what [SocialSafe](http://socialsafe.net/), [ThinkUp](http://thinkup.com/), [Klout](http://klout.com/) (ugh), other social dashboard products do.