## Getting Started

Once the Publish to Apple News plugin has been installed and activated, the next step is configuration. To begin, choose Settings > Apple News from the WordPress Admin panel.

![Apple News Settings Menu](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/settings-menu.png)

This plugin is not responsible for setting up or managing your News Publisher channel with Apple, nor does using this plugin guarantee that Apple News will accept your content. Please see the [Apple Developer](https://developer.apple.com/) and [Apple News Publisher documentation](https://developer.apple.com/news-publisher/) and terms on [Apple's website](http://www.apple.com/) for complete information.

## API Settings

To enable content from your WordPress blog to be published to your Apple News channel, you must obtain and enter your Apple News API credentials from Apple. These can be found in your [iCloud Publisher account](https://www.icloud.com/#newspublisher) under Channel Info > API Key.

![iCloud API Key](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/icloud-api-key.png)

Please note that once you obtain your secret, it cannot be obtained again unless you replace the API Key. Once you have these settings, copy them into the API Key, Secret, and Channel fields at the top of the Apple News settings page. 

![API Settings](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/settings-api-settings.png)

Once entered and if your channel has been approved, you can begin publishing WordPress posts to Apple News.

You will also notice a few more general settings underneath these fields. This determines how content will be published to your Apple News channel from WordPress.

1. **Automatically publish to Apple News**: Set this to 'yes' to automatically publish every post to your Apple News channel when it's published in WordPress.
1. **Automatically update Apple News**: Set this to 'yes' to automatically update every published post in Apple News when it's updated in WordPress.
1. **Asynchronously publish to Apple News**: Publish to Apple News using a single scheduled event rather than on publish. This is generally only necessary if you're forced to use bundled images and you're having issues with timeouts on publish. We generally recommend leaving this set to 'no' and [using remote images](#advanced-settings).

## Post Type Options

Once your WordPress site has been linked to your Apple News channel, your next step is to configure site-wide general settings that determine how your content will be published to Apple News. You may want to review these site-wide settings on occasion.

The most important setting is the “Automatically Publish to Apple News” setting, located at the bottom of the “Apple News API” subsection of Settings > Apple News.

By default, this option is set to Yes, so that whenever you publish or update an article on your own WordPress site, the article will also be automatically pushed to your Apple News channel, without any additional action or customization on your part. In most cases, this setting is recommended.

If you would instead prefer more granular control over which content is posted to your Apple News channel, set “Automatically Publish…” to No. With this setting, new content posted to your site will not be automatically pushed to your Apple News channel. In this case, you will need to manually push any posts you create, or later modify, to Apple News (this process is described in “Per-Post Settings” below).

## Formatting

The “Formatting” subsection of Settings > Apple News provides options that determine the general appearance for how posts in Apple News should appear. These settings are relatively detailed, giving you a higher level of control over how your content should appear. Note that if you do not apply specific preferences, the default settings have been designed so that your content will have a consistent, professional appearance.

## Advanced Settings

Advanced settings allow you to set custom content height settings. In most cases, the default settings will provide the best results. However, you can also enter custom values if desired (values are typographical point sizes). To return to the default values, simply clear any values entered into these fields.

## Developer Tools