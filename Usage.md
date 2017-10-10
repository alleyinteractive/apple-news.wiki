1. [Publishing and managing articles from the Apple News list](#publishing-and-managing-articles-from-the-apple-news-list)
1. [Publishing from the post edit screen](#publishing-from-the-post-edit-screen)
1. [Tips](#tips)
1. [Troubleshooting](#troubleshooting)
1. [Getting Help](#getting-help)

## Publishing and managing articles from the Apple News list

Once the [configuration steps](configuration) are completed, you're ready to publish content to Apple News. If you've chosen to automatically publish your blog content to Apple News, all posts will automatically be pushed to your Apple News channel when published.

The Apple News menu in the dashboard takes you to a list of posts that are eligible for publishing to Apple News. Either click the top menu or the submenu labeled "Articles".

![Apple News Menu](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/apple-news-menu-articles.png)

It includes all posts of the types you've selected in [Post Type Options](configuration#post-type-options) that are published.

![Apple News List](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/apple-news-list.png)

The Apple News list gives you full control over all content in your Apple News channel. Let's look at all of the features available.

### Columns

The columns of the table provide the following information about each post:

**Title**: The title of the post in WordPress.

**Last updated at**: The last time the post was updated in Apple News.

**Apple News Status**: This is the live status of the post in Apple News. It can be any of the following values:

* PROCESSING: The article has been published and is going through processing.
* LIVE: The article has been published, finished processing, and is visible in the News app.
* PROCESSING_UPDATE: A previous version of the article is visible in the News app, and an update is currently in processing.
* TAKEN_DOWN: The article was previously visible in the News app, but was taken down.
* FAILED_PROCESSING: The article failed during processing and is not visible in the News app.
* FAILED_PROCESSING_UPDATE: A previous version of the article is visible in the News app, but an update failed during processing.

Please see the [Apple News API Reference](https://developer.apple.com/library/content/documentation/General/Conceptual/News_API_Ref/ReadArticle.html#//apple_ref/doc/uid/TP40015409-CH13-SW1) for more information.

**Sync Status**: This indicates the status of the post as it is currently synced with Apple News. This can be any of the following values:

* Not published: Never sent to Apple News.
* Published: Live in Apple News.
* Pending: Sent to Apple News, but pending going live.
* Needs to be updated: Live in Apple News, but there are changes in WordPress that need to be sent to Apple News.
* Deleted: Previously published, but now removed from Apple News.

### Search and filter posts
The fields at the top of the table can be used to filter posts by the following criteria:

**Status**: This is the current status of the post in Apple News and can be one of the following:

* Published: Published and live in your Apple News channel
* Not Published: Never sent to Apple News.
* Pending: Sent to Apple News, but not yet live.
* Deleted: Deleted from your Apple News channel.

**Show Posts From** and **Show Posts To**: Use a date picker to select posts that were published only within a certain date range.

**Search**: Use the box at the left to search posts by title, excerpt or content.

There are also standard pagination controls at the top and bottom to manually page through the posts.

### Bulk publishing

Using the checkboxes at the left and the bulk actions menu at the top left, you can select multiple posts to publish.

1. Check off the posts you want to bulk publish or click the box at the very top to select all posts on that screen.
1. Select "Publish" from the bulk actions menu in the top left.
1. Click "Apply" next to the bulk publishing menu to start the process. You'll be taken to a screen where you can review the posts to be published. ![Bulk Publishing](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/bulk-export-pending.png)
1. If all looks OK, click the Publish All button to get started. **Do not leave this screen until all posts are successfully published.** When bulk publishing is complete, posts will be marked as status Success and the Publish All button text will change to Done. ![Bulk Publishing Success](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/bulk-export-success.png)

### Publishing Individual Posts

If you mouse over the row of any unpublished post in the table, you'll see an action for Publish.

![Unpublished Row Actions](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/table-row-actions-unpublished.png)

Clicking that link will start the process to publish an individual post. You'll be taken to a screen where you can set post specific options.

![Publish Options](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/publish-from-list.png)

**Sections**: These correspond to the sections that you've [defined in your Apple News channel]().

**Preview**: Whether or not to publish this as a draft. These will appear in the list of "Drafts from CMS" in iCloud Publisher. Please note that if your channel is not yet approved by Apple, you can only publish as draft.

**Sponsored**: Whether or not this is a sponsored post. Apple News will display a small indicator that this is a sponsored post in your channel. Sponsored posts are not allowed without this designation.

**Maturity Rating**: This allows you to set an optional maturity rating on the post. Values can be Kids, Mature or General. For more information on maturity ratings, please read the [Create Article endpoint documentation in the Apple News API Reference](https://developer.apple.com/library/content/documentation/General/Conceptual/News_API_Ref/CreateArticle.html#//apple_ref/doc/uid/TP40015409-CH14-SW1).

**Pull quote**: This is where you can defined a pull quote to appear in the middle of your article. See [Formatting Options](configuration#pull-quote) and the [Apple News Format Reference](https://developer.apple.com/library/content/documentation/General/Conceptual/Apple_News_Format_Ref/Pullquote.html#//apple_ref/doc/uid/TP40015408-CH31-SW1) for more information.

**Pull quote position**: This determines whether the pull quote appears in the top third, middle or bottom third of the post content.

**Cover art**: You can set one or more cover art images below. Only one image is required in order to enable cover art functionality. The image you provide will be cropped and/or resized to the minimum dimensions listed, and smaller versions will be created by Apple News as necessary. You can read more about how cover art is used in the [Apple News Format Reference](https://developer.apple.com/library/content/documentation/General/Conceptual/Apple_News_Format_Ref/CoverArt.html#//apple_ref/doc/uid/TP40015408-CH108-SW1).

When you're ready to publish, just click Save Settings and Publish to Apple News. All settings entered are stored with the post and can be edited later from the [Apple News meta box on the post edit screen](#publishing-from-the-post-edit-screen).

If all goes well, you'll see the following success notice in the dashboard:

![Success Notice](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/success-notice.png)

Please note that if you are using asynchronous publishing, you may not see the message immediately.

### Downloading posts

You can download the [Apple News format JSON file](https://developer.apple.com/library/content/documentation/General/Conceptual/Apple_News_Format_Ref/AppleNewsFormat.html#//apple_ref/doc/uid/TP40015408-CH79-SW1) for any post whether published or not by clicking on the Download link pictured above. This will create a file named like `article-1234.json` where 1234 is the actual post ID. Please note that if you're using these files with the [News Preview tool](#using-the-news-preview-tool), you have to rename them to `article.json`. The post ID is included by default in case you want to export multiple files so they won't overwrite each other.

Unfortunately, if you're [using bundled images](Configuration#image-settings), they don't export with the JSON file. This is in order to maintain compatibility with the widest range of web hosts since some won't allow us to dynamically produce a ZIP file containing all the post content.

### Updating posts

Once a post is published to Apple News, the available row actions available change.

![Published Row Actions](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/table-row-actions-published.png)

If you are not using [automatic updates](Configuration#api-settings) you can simply click Publish again to update the post. If the post needs updating, it will be noted as "Needs to be updated" in the Sync Status column. If the post does not need to be updated, nothing will happen when you click Publish.

### Deleting posts

If you need to delete a published post from Apple News, simply click the Delete link next to that post and confirm that you want to delete it. Apple News will display a placeholder indicating that the post is no longer available.

### Sharing posts
If you click the "Copy News URL" link, the plugin will display the direct link to the post in Apple News. If accessed from a device with the app installed, your post will open in Apple News. If clicked from a desktop or incompatible device, it will automatically redirect back to the URL for the post on your website, referred to as the "canonical URL".

![News URL](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/news-url.png)

### Resetting a stuck post
Occasionally, an error might cause a post to get stuck in pending status. If you're certain this has happened and the post isn't ever going to publish, you can click the Reset link for the post and then try to publish it again.

![Apple News List](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/apple-news-list-reset.png)

## Publishing from the post edit screen

All of the functionality described [in the previous section](#publishing-individual-posts) for publishing articles is also available on the post edit screen. Please make sure you've [enabled the Apple News meta box](Configuration#post-type-options) in your settings. Since we've previously described these fields, we won't go into detail again but instead focus on the workflow from the post edit screen.

![Apple News Meta Box](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/edit-post-metabox.png)

Just as from the [Apple News list](#publishing-individual-posts), you can enter all the same post-specific information right here on the post edit screen. Just as with any other meta box, all of the information here saves when the post is saved, even if it's not yet published. This is especially useful if you're using automatic publishing. This allows you to preconfigure posts for Apple News before they go live.

Please note that some of the fields are collapsed by default in order to not clutter the interface. Simply click on the desired section and the fields will be exposed, similar to the WordPress customizer.

If you're ready to publish the post to Apple News and it's already been published in WordPress, simply click the Publish to Apple News button at the bottom of the meta box. Please note that if you have [automatic publishing enabled](Configuration#api-settings) you will not see this button since the post will be automatically published to Apple News when it's published in WordPress.

Once the post is published, the button will be replaced with information about the post in Apple News:

![Publish Information](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/publish-information.png)

## Tips

In general, little effort should be required to prepare your content itself for publishing to Apple News once you've configured this plugin to your desired settings. Even so, these simple tips will help your content look its best:

### Controlling Image Placement

By default, images inserted in your content will be placed inline, and will follow WordPress placement rules. You may find your images will be presented better within Apple News if you take the time to set the appearance of each image. To do this, in the WordPress text editor, click on an image, which will display a contextual alignment menu. This will provide you with a series of simple granular controls, allowing you to determine more precisely where each image will be displayed when your post appears in Apple News.

Note that images smaller than the body width on a given device will always be aligned. If you want to display an image without alignment, make sure it's big enough to be full width.

### Cover Art

The featured image on your post will be used as the default Apple News cover image. The image will displayed full width at the top of the selected post. If no featured image is found, the first available image in the post will be used as the cover and will be automatically removed from the body in order to avoid duplication.

You can also specify specific cover art images when publishing both from the [post edit screen](usage#publishing-from-the-post-edit-screen) and the [Apple News list](usage#publishing-and-managing-articles-from-the-apple-news-list).

You can read more about how cover art is used in the [Apple News Format Reference](https://developer.apple.com/library/content/documentation/General/Conceptual/Apple_News_Format_Ref/CoverArt.html#//apple_ref/doc/uid/TP40015408-CH108-SW1).

### Video in Feed

Apple News also support videos in the Apple News feed provided to readers in the app. If you have an HTML5 compatible MP4 `<video>` in your post, the first one that is detected will automatically be added to the Apple News meta data for use by Apple News. If your video includes a poster image, it will also automatically be provided to Apple News as the stillURL for that video.

For more information on how videos are used in the Apple News feed, please refer to the documentation for videoURL in the [Apple News Format Reference](https://developer.apple.com/library/content/documentation/General/Conceptual/Apple_News_Format_Ref/Metadata.html).

### Image Galleries

You can add image galleries the same way you do in WordPress, by using the “Add Media” button in the WordPress editor. Once there, navigate to “Create Gallery” and choose any images you want. By default, galleries will be shown as a horizontal slide. If desired, you can change this to “Mosaic” style in the plugin settings. Captions in galleries are also automatically included in Apple News. For more information on galleries, see the [Apple News Format Reference](https://developer.apple.com/library/content/documentation/General/Conceptual/Apple_News_Format_Ref/Gallery.html#//apple_ref/doc/uid/TP40015408-CH17-SW1).

### Embeds

The following embeds in your WordPress content are supported by the plugin and automatically converted into Apple News components:

* HTML5 Audio
* HTML5 Video
* YouTube
* Vimeo
* Instagram
* Twitter
* Facebook

### Advertisement

While this plugin is not responsible for managing advertising options for your Apple News channel, it does provide simple settings to help you prepare your content for this. Please see the Apple News Publisher and iAds documentation and terms on Apple's website for more information about advertising options on Apple News.

By default, your exported posts should be ready to include advertising content somewhere in the middle of your content. If you don't want your WordPress content to be prepared in this way, simply set the “Advertisement” option in the plugin settings to No.

## Troubleshooting

### Using the News Preview tool

Apple provides a handy tool called the [News Preview tool](https://developer.apple.com/news-preview/) to let you preview how posts will look in Apple News. You'll also need to install [Xcode](https://developer.apple.com/xcode/) in order to use the Simulator for various iOS devices. Unfortunately there is currently no equivalent for non-macOS users.

To use the News Preview tool, open the tool and go to the News Preview menu and select Preferences.

![News Preview Menu](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/news-preview-menu.png)

Enter your [channel ID](configuration#api-settings) which you can copy and paste from the [Apple News API Settings](configuration#api-settings).

![News Preview Settings](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/news-preview-settings.png)

You can then simply drag and drop any exported JSON file from the Apple News plugin. Please remember to rename the file to exactly `article.json`. If you are using bundled images, you must manually export those from WordPress (right clicking and saving to your desktop works fine) and place all of the images and the `article.json` file into a folder before dragging onto the News Preview tool.

![News Preview Tool](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/news-preview-tool.png)

If there are errors, the tool will let you know or simply display a check mark at the left if all is OK. You can then click on any of the available devices at the right to preview your content in that device. Note that if you make changes to the `article.json` file, the News Preview tool will automatically refresh the Simulator.

If you are on a Mac, we strongly suggest you try to resolve problems using the News Preview tool before reaching out for support.

### Resolving Image Issues

Until recently, Apple News required all images to be bundled with the API request. Some hosts do not support allow_url_fopen, which is required for this functionality to work. Apple News now supports remote images so if you are experiencing any errors with images, please go to Settings > Apple News and set Use Remote Images to 'yes' under Advanced Settings. Please note that in order for this to work, your images must be publicly accessible which is the case for most sites. However, if you're testing on a local development site, your images are likely not accessible and therefore you should set this to 'no'.

### Checking for errors

If a post is stuck pending publishing to Apple News and no error notice was received in the WordPress dashboard, this likely means that a fatal error occurred during publishing. In order to find out what happened, please check your PHP error logs. This is important troubleshooting information to provide when asking for support. If you don't know where the error logs are located for your site, please ask your web host.

### Post is stuck in pending

See [resetting a stuck post](#resetting-a-stuck-post).

## Getting Help

If the above fails and you need to ask the developers for help, there are some steps you can take to provide us with all of the information we will need in order to diagnose and reproduce your issue:

* Copy the contents of the Text tab in the WordPress editor for an article that is failing and put it in a [Pastebin](https://pastebin.com/). Include the link to the Pastebin in your issue report.
* Export the JSON for the article that is failing from the main Apple News post list screen, paste the JSON into a Pastebin, and include the link to the Pastebin in your issue report.
* Enable [debug mode](configuration#developer-tools) in the Developer Tools section of the Settings screen and attach the error report via a Pastebin link.
* Include any PHP errors from your server that are related to Publish to Apple News in your issue report via a Pastebin link.