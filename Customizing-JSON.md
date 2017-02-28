For advanced users, the Apple News plugin allows you to customize JSON. Each Apple News component that is handled by the plugin has one or more JSON specs for the main component JSON, layouts and/or styles. Some components have multiple specs for each of those if they have different visual appearances in different contexts. Editing these specs allows you to implement more advanced features from [Apple News Format](https://developer.apple.com/library/content/documentation/General/Conceptual/Apple_News_Format_Ref/Component.html#//apple_ref/doc/uid/TP40015408-CH5-SW1) than can be handled via [theme settings](Themes).

To get started, go to Customize JSON from the Apple News menu:

![Apple News Menu](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/apple-news-menu-json.png)

Next, select the component you wish to edit from the dropdown:

![Component JSON dropdown](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/json-select-component.png)

You will then see a form that shows the editable JSON specs for that component. 

![Component JSON editing](https://github.com/alleyinteractive/apple-news/blob/master/assets/images/json-edit-component.png)

Some specs will include values in the format `%%token%%`. These are tokens that represent dynamic values that will be inserted into the JSON when the post is published to Apple News. These may be post-specific values or values that come from the theme. You may remove tokens if you want, but you cannot add new ones since there are a specific set of tokens that are supported by each spec.

When you have finished editing, click the Save JSON button. The new specs will now be used for that component when publishing posts to Apple News moving forward.

The following components and JSON specs are supported:

## Advertisement

### JSON
Main component JSON.

### Layout
The default component layout.
