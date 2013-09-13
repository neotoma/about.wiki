When we sync data from source social networks into user storage (e.g. Dropbox), we need to store it so that it's usable by both computers and humans for the use cases we care about. Here are some proposals for those format(s), organized by end user use case.

### Sync (aka online backup)

Human-readable, nicely formatted. Interlinked and easy to navigate between related items. Ideally also render media attachments (images, video).

**Proposal: HTML with source-specific styling**, ie render Facebook posts like Facebook does, tweets like Twitter does, etc.

Alternatives:
  * HTML with standardized, source-independent styling
  * Plain text
  * [oEmbed](http://oembed.com/) or something similar? Didn't find much.
  * Spreadsheet, e.g. Zoho, Excel, Google Docs
  * Styled spreadsheet, e.g. Ning, Salesforce
  * Screenshot images
  * Other proprietary

HTML is by far the best bang for our buck. Source-specific formatting is familiar, builds trust since it looks like we "got it right", and might be easier to do. Generic formatting is consistent across source types, and isn't as susceptible to skew over time. We should see if  [SocialSafe](http://socialsafe.net/), [ThinkUp](http://thinkup.com/), etc have existing generic templates.

Source-specific styles can be full desktop/web experience, embedded, or archive. See examples at the bottom of this page.

Implementation detail: can't store and serve multi-file site (HTML, CSS, images, etc) on Dropbox since it doesn't support long-lived URLs to raw files. Maybe other cloud storage providers do? One workaround is embedded images (e.g. w/CDATA). Definitely not ideal. Obviously not a problem on local HDD though. Maybe just require Dropbox client to d/l to hard drive for full experience?


### Republish elsewhere

Machine-readable full data. Needs conversion but no data loss.

**Proposal: [ActivityStreams](http://activitystrea.ms/).**

Alternatives:
  * [Atom](http://atomenabled.org/)
  * Source-specific API data, all JSON. Facebook is [Graph API](https://developers.facebook.com/docs/reference/api/), Twitter is [JSON tweet objects](https://dev.twitter.com/docs/api/1.1/get/statuses/show/%3Aid) and entities. G+ is [extended ActivityStreams](https://developers.google.com/+/api/latest/activities#resource).
  * Our own proprietary structured format, maybe in our own database schema.
  * ...?

UI: Need sync status dashboard similar to the one for synching from sources to storage. Otherwise rendering is live in destination, so no need for our own format.


### Personal analytics

Source data is same machine-readable format for republishing elsewhere. Final destination is database and/or data warehouse. Trivially shardable by user, no aggregation or joins across users, so simple (eventually sharded) Postgres or MySQL is probably fine.

UI: lots of personal analytics examples. Investigate what [SocialSafe](http://socialsafe.net/), [ThinkUp](http://thinkup.com/), [Klout](http://klout.com/) (ugh), other social dashboard products do.

### Appendix: current source styles

Facebook web:

![facebook_web](https://f.cloud.github.com/assets/778068/1136573/af82a7d4-1c46-11e3-8d1b-523935b0b68a.png)

Facebook archive:

![facebook_archive](https://f.cloud.github.com/assets/778068/1136571/af6272c0-1c46-11e3-8172-f63c43050508.png)

Twitter archive:

![twitter_archive](https://f.cloud.github.com/assets/778068/1136576/af82f8a6-1c46-11e3-944f-16153a126e3a.png)

Twitter web:

![twitter_web](https://f.cloud.github.com/assets/778068/1136575/af848bbc-1c46-11e3-8646-8955fb0d7c9e.png)

Google  archive:

![google _archive](https://f.cloud.github.com/assets/778068/1136572/af82591e-1c46-11e3-823e-ac82db5f9f7d.png)

Google  web:

![google _web](https://f.cloud.github.com/assets/778068/1136574/af83a9e0-1c46-11e3-8424-220c34043fce.png)
