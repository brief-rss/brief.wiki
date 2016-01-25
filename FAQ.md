### How to install the latest Brief version?

Please install Brief from AMO:
 - [stable version](https://addons.mozilla.org/firefox/downloads/latest/4578/addon-4578-latest.xpi?src=gh-faq)
 - [development version](https://addons.mozilla.org/firefox/downloads/latest-beta/4578/addon-4578-latest.xpi?src=gh-faq)

You may also be able to install the most recent Brief development version using https://addons.mozilla.org/en-US/firefox/addon/github-extension-installer/. That add-on allows direct installation from Github by adding a button "install to firefox" in the Github page. However, please note that in this way you try to install an unsigned version which may be disabled by Firefox.

### Why are Youtube entries often marked as unread and "(updated)"?

The RSS/Atom feeds can mark an item as "updated", in which case Brief marks them as updated too. It also returns them to the unread state if not disabled in the feed settings ("Don't mark changed items back as unread"). This is often what you want if the author adds updates to an old post.

Unfortunately, Youtube updates items over-eagerly. It marks them updated not only on author's modifications, but also on some events like new comments, new likes or maybe even new views (not sure of the exact event list). As a workaround, I'd recommend that you disable the mark-back-unread setting for these feeds.

This functionality was broken in Brief 2.0-2.1 series and fixed in 2.2, so one may think it to be a regression in Brief. It's not; in fact, it is a bugfix that Youtube does not play nice with.

