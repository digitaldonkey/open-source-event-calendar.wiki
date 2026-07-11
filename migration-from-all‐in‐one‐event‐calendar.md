### Move tables

When replacing the all-in-one-event-calendar plugin with open-source-event-calendar, no events are initially displayed. 

Copy the data from the _ai1ec_*_ tables to the _osec_*_ tables. 

After that, I still didn't see any entries because the actual content is in entries in the **wp_post** table. Filtering is done on the **post_type** column here. 
You need to  **replace** the **post_type** value _ai1ec_event_ with _osec_event_.

There are no ai1ec_posts at the database level now, as OSEC uses a new post_type.

### Keep user calendar subscriptions working

Previously, subscriptions used the URL:

?plugin=all-in-one-event-calendar&controller=ai1ec_exporter_controller&action=export_events&no_html=true

With the new plugin, subscriptions now use:

?plugin=open-source-event-calendar&controller=osec_exporter_controller&action=export_events&no_html=true

```
define('OSEC_LEGACY_FEED_URIS', true)
```

will provide the legacy Uris. 

### Fallback for serialized cost data

Define `OSEC_LEGACY_COST_SERIALIZED=TRUE` to support the old storage format.

([TBD #46](https://github.com/digitaldonkey/open-source-event-calendar/issues/46))


Thanks to [tosate](https://github.com/tosate) who did it first. [here](/digitaldonkey/open-source-event-calendar/issues/12)

