## `apply_filters( 'apple_news_dropcap', $use_dropcap, $html, $theme, $post_id )`

Allows the active theme to be filtered during export on a per-post basis.

## Parameters

**`$use_dropcap`**

*(bool)* Whether to apply a dropcap to this paragraph or not.

**`$html`**

*(string)* The post content to filter.

**`$theme`**

*(\Apple_Exporter\Theme)* The theme whose dropcap options are used.

**`$post_id`**

*(int)* The id of the post whose content we're parsing.

## Source

[`includes/apple-exporter/components/class-body.php`](/alleyinteractive/apple-news/blob/develop/includes/apple-exporter/components/class-body.php)
