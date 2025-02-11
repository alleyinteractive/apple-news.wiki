## `apply_filters( 'apple_news_exporter_cover_url', ?string $url, ?string $provider, int $post_id )`

Filters the URL to the cover media of an article before it is sent to Apple News.

The URL may be an image URL, video file URL, or a URL to an embeddable external video, depending on the provider of cover media for the article.

**$url**

*(string|null)* The cover media URL for the post.

**$provider**

*(string|null)* The provider of the cover media.

**$post_id**

*(int)* The ID of the post.

## Source

[`admin/apple-actions/index/class-export.php`](/alleyinteractive/apple-news/blob/develop/admin/apple-actions/index/class-export.php)
