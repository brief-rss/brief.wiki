# Customizing Brief's look

You can change Brief's look using CSS. To add custom style rules open Brief's options and enter your custom CSS in the text field under the "Customize Brief's Look" header. Your modifications will be applied on top of the default style defined in the following files: [main], [feed list], [feed header]; [feed view] (with extra styles for [full item view] and [headlines view]).

[main]: https://github.com/brief-rss/brief/blob/master/skin/brief.css
[feed list]: https://github.com/brief-rss/brief/blob/master/skin/feedlist.css
[feed header]: https://github.com/brief-rss/brief/blob/master/skin/feedview-header.css
[feed view]: https://github.com/brief-rss/brief/blob/master/skin/content/feedview.css
[full item view]: https://github.com/brief-rss/brief/blob/master/skin/content/full-view.css
[headlines view]: https://github.com/brief-rss/brief/blob/master/skin/content/headlines-view.css

The structure of the feed view can be studied with Firefox DevTools (F12) to understand the required selectors. The structure is semi-stable: it can be modified in minor Brief versions, but usually that's not done and any modifications will be reflected in the release notes.