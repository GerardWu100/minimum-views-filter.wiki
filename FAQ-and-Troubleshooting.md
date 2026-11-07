# FAQ and Troubleshooting

**I changed the minimum but nothing changed.**
After updating the extension files, reload the extension (`chrome://extensions` →
**Reload**) *and* the X/YouTube tab. Check that you are on X Home, and that the
author is not whitelisted.

**Why is there a vertical line between two unrelated X posts?**
A low-view reply between them was hidden. Update to 1.14.1 or later; see
[[X Threads and Thread Lines]].

**A post with few views is still visible.**
Likely reasons: its view count is not on the card yet (unknown counts stay
visible by default); it passed the X keep rule; the author is whitelisted; or you
are not on an allowed page. Before 1.16.0, a post with very few views (for
example 2 likes on 10 views) could pass the keep rule; it now needs at least 100
views first.

**Does hiding stop X or YouTube from learning about me?**
No. The extension only changes what you see. The site may still log that it
served the card, and it learns from your other activity.

**Does it work with my other extensions?**
It only adds and removes its own `data-minimum-views-*` attributes. It was
checked alongside Control Panel for Twitter, uBlock Origin, SponsorBlock,
DeArrow and others, but full compatibility with every setting or user script is
not guaranteed.

**Firefox says "Permission needed".**
`about:addons` → **Minimum Views Filter** → **Permissions and data** → allow
X/Twitter and YouTube, then reload the feed.

**X posts are hidden, but Statistics shows no new X entries.**
Before 1.15.1, a tab left open while the extension was reloaded or updated kept
running the old page script. It still hid posts, but it could no longer save
statistics. Update to 1.15.1 or later, which replaces that old script in open
tabs by itself. On an older version, reload the X tab.

**Something else looks wrong.**
[Open an issue](https://github.com/GerardWu100/minimum-views-filter/issues) with
a screenshot, the page URL type (X Home, YouTube Home, …), and the extension
version.
