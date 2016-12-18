There are numerous action and filter hooks throughout the plugin to allow for advanced users to customize virtually any aspect of the article before it's sent to Apple News. Many larger publishers have used these hooks to create detailed custom templates or modify the post content specifically for Apple News. If you're unfamiliar with hooks in WordPress, the core documentation on [actions](https://developer.wordpress.org/reference/functions/add_action/) and [filters](https://developer.wordpress.org/reference/functions/add_filter/) is a great place to start.

We're providing documentation here on these hooks so everyone is aware of what's available, but as always it's best to view them in the source code and see them in action if you need more clarity on how they can be used. We've listed all hooks below by file to make it easy for you to find them if needed.

## Action hooks

### admin/class-admin-apple-async.php

`do_action( 'apple_news_before_async_push' );`

This action fires before an article is pushed to Apple News in asynchronous mode.

`do_action( 'apple_news_after_async_push' );`

This action fires after an article is pushed to Apple News in asynchronous mode.

### admin/class-admin-apple-news-list-table.php

`do_action( 'apple_news_extra_tablenav' );`

This action allows you to add additional filter or navigational options to the Apple News list table.

### admin/apple-actions/index/class-delete.php

`do_action( 'apple_news_before_delete', $remote_id, $this->id );`

This action fires before an article is deleted from Apple News. `$remote_id` is the Apple News ID and `$this->id` corresponds to the WordPress post ID.

`do_action( 'apple_news_after_delete', $remote_id, $this->id );`

This action fires after an article is deleted from Apple News. `$remote_id` is the Apple News ID and `$this->id` is the WordPress post ID.

### admin/apple-actions/index/class-export.php

`do_action( 'apple_news_do_fetch_exporter', $this->id );`

This action fires before the Apple News Exporter is initialized, which is the class that is primarily responsible for directing the conversion from WordPress to Apple News format. If you needed to modify the post in some way prior to this process starting, this is a good place to hook. `$this->id` is the WordPress post ID.

### admin/apple-actions/index/class-push.php

`do_action( 'apple_news_before_push', $this->id );`

This action fires before a post is pushed to Apple News. `$this->id` is the WordPress post ID.

`do_action( 'apple_news_after_push', $this->id, $result );`

This action fires after a post is pushed to Apple News. `$this->id` is the WordPress post ID and `$result` contains an array with the full API response from Apple News.

## Filter hooks