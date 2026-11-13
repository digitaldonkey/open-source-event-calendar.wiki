### Preparation

To migrate from *All in One Event Calendar* to *Open Source Event Calendar*:

1. Disable the *All in One Event Calendar* plugin, but don't delete it for now.
2. Install the *Open Source Event Calendar* via WordPress, or manually.
3. Enable the *Open Source Event Calendar*.

This is needed to prevent any potential conflict to occur. During the migration by the author of this Wiki page, *Open Source Event Calendar* was unable to start unless *All in One Event Calendar* has been disabled.

### Database Migration

When *Open Source Event Calendar* is first installed, no events are initially displayed, one needs to migrate the database tables manually. Before modifying the database using the following steps, create a full backup via `mysqldump`, `mariadb-dump`, or any other tools.

#### Review Tables

First, connect to your MySQL or MariaDB database with WordPress's database credential, switch to the WordPress database as the current active database via `USE DATABASE <name>;`.

After switching to the database, review all tables first (as an example, the server used here is MariaDB, and the WordPress database is named `wp`).

```
MariaDB [wp]> show tables;
+--------------------------------+
| Tables_in_wp                   |
+--------------------------------+
| wp_ai1ec_event_category_meta   |
| wp_ai1ec_event_feeds           |
| wp_ai1ec_event_instances       |
| wp_ai1ec_events                |
| ...                            |
| wp_osec_event_category_meta    |
| wp_osec_event_feeds            |
| wp_osec_event_instances        |
| wp_osec_events                 |
| ...                            |
+--------------------------------+
33 rows in set (0.003 sec)
```

We can see the old tables created by *All in One Event Calendar*: `wp_ai1ec_event_category_meta`, `wp_ai1ec_event_feeds`, `wp_ai1ec_event_instances`, `wp_ai1ec_events`, and the newer tables created by *Open Source Event Calendar*: `wp_osec_event_category_meta`, `wp_osec_event_feeds`, `wp_osec_event_instances`, `wp_osec_events`.

Note: Currently, due to a [compatibility problem](https://github.com/digitaldonkey/open-source-event-calendar/issues/84) on some database servers, `wp_osec_event_feeds` may not be created correctly. You should solve this problem first.

Our goal is to rename all the older tables to newer ones. Since *Open Source Event Calendar* has empty tables, we can delete the newer tables first. Before doing so, ensure these tables are absolutely empty.

```
MariaDB [wp]> SELECT * FROM wp_osec_event_category_meta;
Empty set (0.006 sec)

MariaDB [wp]> SELECT * FROM wp_osec_event_feeds;
Empty set (0.006 sec)

MariaDB [wp]> SELECT * FROM wp_osec_event_instances;
Empty set (0.004 sec)

MariaDB [wp]> SELECT * FROM wp_osec_events;
Empty set (0.004 sec)
```

#### Delete Tables

After checking, one can remove these empty new tables :

```
MariaDB [wp]> DROP TABLE wp_osec_event_category_meta;
Query OK, 0 rows affected (0.119 sec)

MariaDB [wp]> DROP TABLE wp_osec_event_feeds;
Query OK, 0 rows affected (0.041 sec)

MariaDB [wp]> DROP TABLE wp_osec_event_instances;
Query OK, 0 rows affected (0.045 sec)

MariaDB [wp]> DROP TABLE wp_osec_events;
Query OK, 0 rows affected (0.047 sec)
```

#### Rename Tables

Finally, rename all older tables to newer names:

```
MariaDB [wp]> RENAME TABLE wp_ai1ec_event_category_meta TO wp_osec_event_category_meta;
Query OK, 0 rows affected (0.060 sec)

MariaDB [wp]> RENAME TABLE wp_ai1ec_event_feeds TO wp_osec_event_feeds;
Query OK, 0 rows affected (0.051 sec)

MariaDB [wp]> RENAME TABLE wp_ai1ec_event_instances TO wp_osec_event_instances;
Query OK, 0 rows affected (0.053 sec)

MariaDB [wp]> RENAME TABLE wp_ai1ec_events TO wp_osec_events;
Query OK, 0 rows affected (0.048 sec)
```

#### Changing `post_type` in `wp_posts`

After renaming tables, the migration is incomplete. *Open Source Event Calendar* won't show any events, because the actual content is in entries in the **wp_post** table. Filtering is done on the **post_type** column here, events were stored as posts with `post_type = 'ai1ec_event'`.

One can review these posts via:

```
MariaDB [wp]> SELECT * FROM wp_posts WHERE post_type='ai1ec_event';
```

If the data entries look correct, for all `ai1ec_event` posts, rewrite their `post_type` field to `osec_event_`. One can do this with the following SQL statement:

```
MariaDB [wp]> UPDATE wp_posts SET post_type='osec_event' WHERE post_type='ai1ec_event';
Query OK, 569 rows affected (0.666 sec)
Rows matched: 569  Changed: 569  Warnings: 0
```

### Finalizing Migration 

The database migration is complete. After the database migration, *Open Source Event Calendar* should recognize all events created by the *All in One Event Calendar*. It's now safe to delete *All in One Event Calendar*.

However, additional settings are needed for compatibility.

#### Fallback for serialized cost data

After migration, the "Cost" field of all previous events will not be correctly displayed, instead, only raw strings used internally by the plugin code appears. To solve this problem, Define `OSEC_LEGACY_COST_SERIALIZED=TRUE` to support the old storage format ([TBD #46](https://github.com/digitaldonkey/open-source-event-calendar/issues/46)). One can do this by adding a local constant file at `wp-content/plugins/open-source-event-calendar/constants-local.php`:

```php
<?php
function osec_initiate_constants_local($osec_base_dir, $osec_base_url) {
    define('OSEC_LEGACY_COST_SERIALIZED', true);
}
```

Thanks to [tosate](https://github.com/tosate) who did it first. [here](/digitaldonkey/open-source-event-calendar/issues/12)

#### Keep user calendar subscriptions working

Previously, subscriptions used the URL:

    ?plugin=all-in-one-event-calendar&controller=ai1ec_exporter_controller&action=export_events&no_html=true

With the new plugin, subscriptions now use:

    ?plugin=open-source-event-calendar&controller=osec_exporter_controller&action=export_events&no_html=true

One can add URL rewrite rules to redirect older URLs to newer ones. Alternatively, the variable `OSEC_LEGACY_FEED_URIS` will provide the legacy URIs,

```php
<?php
function osec_initiate_constants_local($osec_base_dir, $osec_base_url) {
    define('OSEC_LEGACY_COST_SERIALIZED', true);
    define('OSEC_LEGACY_FEED_URIS', true);
}
```

## wp-config.php / wp-cli

Alternatively, one can also define these variables via `wp-config.php`
(manually or programmatically). This can be useful for automation with
`wp cli`, which only supports modifying `wp-config.php`:

    wp config set OSEC_LEGACY_COST_SERIALIZED true
    wp config set OSEC_LEGACY_FEED_URIS true

    wp plugin install open-source-event-calendar
    wp plugin activate open-source-event-calendar
