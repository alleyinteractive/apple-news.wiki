1. [Publishing from the post edit screen](#publishing-from-the-post-edit-screen)
1. [Publishing and managing articles from the Apple News list](#publishing-and-managing-articles-from-the-apple-news-list)
1. [Action and filter hooks](#action-and-filter-hooks)
1. [Troubleshooting](#troubleshooting)

## Publishing and managing articles from the Apple News list

Once the [configuration steps](configuration) are completed, you're ready to publish content to Apple News. If you've chosen to automatically publish your blog content to Apple News, all posts will automatically be pushed to your Apple News channel when published.

The Apple News menu in the dashboard takes you to a list of posts that are eligible for publishing to Apple News.

![Apple News Menu](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/apple-news-menu.png) 

It includes all posts of the types you've selected in [Post Type Options](configuration#post-type-options) that are published.

![Apple News List](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/apple-news-list.png)

The Apple News list gives you full control over all content in your Apple News channel. Let's look at all of the features available.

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
1. Click "Apply" next to the bulk publishing menu to start the process. You'll be taken to a screen where you can review the posts to be published. ![Bulk Publishing](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/bulk-export-pending.png)
1. If all looks OK, click the Publish All button to get started. **Do not leave this screen until all posts are successfully published.** When bulk publishing is complete, posts will be marked as status Success and the Publish All button text will change to Done. ![Bulk Publishing Success](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/bulk-export-success.png)

### Publishing Individual Posts

If you mouse over the row of any unpublished post in the table, you'll see an action for Publish.

![Unpublished Row Actions](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/table-row-actions-unpublished.png)

Clicking that link will start the process to publish an individual post. You'll be taken to a screen where you can set post specific options.

![Publish Options](https://github.com/alleyinteractive/apple-news/blob/242-documentation/assets/images/publish-from-list.png)

**Sections**: These correspond to the sections that you've [defined in your Apple News channel]().

**Preview**: Whether or not to publish this as a draft. These will appear in the list of "Drafts from CMS" in iCloud Publisher. Please note that if your channel is not yet approved by Apple, you can only publish as draft.

**Pull quote**: This is where you can defined a pull quote to appear in the middle of your article. See [Formatting Options](configuration#pull-quote) and the [Apple News Publisher documentation](https://developer.apple.com/library/content/documentation/General/Conceptual/Apple_News_Format_Ref/Pullquote.html#//apple_ref/doc/uid/TP40015408-CH31-SW1) for more information.

### Controlling Individual Posts

The top section of the “Apple News” pane provides a dashboard-like view that displays each post you've published on your WordPress blog, as well as whether each post has been published to your Apple News channel, and if so, the date of the latest update. In addition, individual and bulk controls give you granular control over each post.

As described above, if you've chosen to automatically publish content to Apple News, each new post that you publish (or later update) on your own WordPress site will also be automatically pushed to your Apple News channel. In this case, your primary use of these settings will likely be to override any posts you choose not to publish to Apple News.

On the other hand, if you've chosen not to automatically publish your content to Apple News, you will likely use these settings much more frequently. These settings will be the tool you'll use each time you wish to initially publish — or later update — WordPress posts to Apple News.

### Individual Controls

To publish a single post to your Apple News channel (or perform other actions), locate the desired post in the list of your locally published content, and hover your mouse immediately below the post's title. This will display a contextual menu, presenting the following choices: “Download” and “Publish”. In addition, for posts already published to Apple News, two more choices will be displayed: “Delete from Apple News” and “Copy News URL“.

Choosing “Publish” will take you to a screen where you can select the sections to publish to, set the article as a preview, and optionally add a Pull Quote for the selected post. In addition to entering a pull quote, you can choose to place it at the top, middle, or bottom of the selected post. Click the button at the bottom to push the current version of the selected post to Apple News

Choosing “Delete from Apple News” will permanently remove the post from Apple News. You can override either choice at any future time (e.g., a post deleted from Apple News can later be published once again if desired). Note that once a post has been deleted from Apple News, no further updates will automatically be published to Apple News, regardless of whether you've enabled “Automatically Publish to Apple News” in your general settings.

The “Download” option will generate a JSON document describing the selected post to your browser's default Downloads location.

### Bulk Publishing Controls

Bulk actions can be particularly helpful for pushing older content to your Apple News channel. This is because Automatic Publishing only takes effect on content created or modified after the Publish to Apple News plugin has been installed. Therefore, to push a number of pre-existing posts to Apple News, Bulk Publishing can save significant time and redundant steps.

Warning: Using Bulk Publishing for a large number of pre-existing posts at one time may require significant processing time and server resources. It is recommended that you test this feature with smaller batches of pre-existing posts first.

You can choose to publish several posts to your Apple News channel at once, using the Bulk Actions control located at the top left of this section. Simply check any number of desired posts, then select “publish” from the Bulk Actions menu. This will open a page displaying the posts you've selected, and the status of each post as it is pushed to Apple News. Note that while bulk publishing actions are in progress, you should not close your browser window or navigate away from this page. Doing so will halt the bulk action in progress.

Bulk publishing will use the default section for your channel unless you have previously set the channel via the Apple News meta box on the post edit screen.

### Tips

In general, little effort should be required to prepare your content itself for publishing to Apple News once you've configured this plugin to your desired settings. Even so, these simple tips will help your content look its best:

### Controlling Image Placement

By default, images inserted in your content will be placed inline, and will follow WordPress placement rules. You may find your images will be presented better within Apple News if you take the time to set the appearance of each image. To do this, in the WordPress text editor, click on an image, which will display a contextual alignment menu. This will provide you with a series of simple granular controls, allowing you to determine more precisely where each image will be displayed when your post appears in Apple News.

The featured image on your post will automatically be used as the Apple News cover image. If no featured image is found, the first available image in the post will be used as the cover and will be automatically removed from the body in order to avoid duplication.

Note that images smaller than the body width (~1024px) will always be aligned. If you want to display an image without alignment, make sure it's big enough.

### Banners

You may also select an image to appear as a banner at the top of your post. To do this, choose a featured image by clicking on the “Set Featured Image” link when creating or updating a post. The image will displayed full width at the top of the selected post.

### Image Galleries

You can add image galleries the same way you do in WordPress, by using the “Add Media” button in the WordPress editor. Once there, navigate to “Create Gallery” and choose any images you want. Once done, choose to use “Full Size” images instead of thumbnails. By default, galleries will be shown as a horizontal slide; if desired, you can change this to “Mosaic” style in the plugin settings.

### Advertisement

While this plugin is not responsible for managing advertising options for your Apple News channel, it does provide simple settings to help you prepare your content for this. Please see the Apple News Publisher and iAds documentation and terms on Apple's website for more information about advertising options on Apple News.

By default, your exported posts should be ready to include advertising content somewhere in the middle of your content. If you don't want your WordPress content to be prepared in this way, simply set the “Advertisement” option in the plugin settings to No.

## Publishing from the post edit screen

## Action and filter hooks

## Troubleshooting

### Resolving Image Issues

Until recently, Apple News required all images to be bundled with the API request. Some hosts do not support allow_url_fopen, which is required for this functionality to work. Apple News now supports remote images so if you are experiencing any errors with images, please go to Settings > Apple News and set Use Remote Images to 'yes' under Advanced Settings. Please note that in order for this to work, your images must be publicly accessible which is the case for most sites. However, if you're testing on a local development site, your images are likely not accessible and therefore you should set this to 'no'.

### Checking for errors

### Using the News Preview tool

### Debugging