# Docsify Table of Contents

<p align="center">
  <img src="https://docsify.js.org/_media/icon.svg" />
  <br />
  <code>docsify-toc</code>
</p>


**Note**: I won't be adding features but feel free to add pull requests and if they work/pass tests I'll add them in.

This fork was created for use with my own [Docsify-This](https://github.com/hibbitts-design/docsify-this) and various Docsify Starter Kit projects. It also works with standard Docsify 5 sites.

**View the demo:** https://paulhibbitts.github.io/docsify-toc-demo/ (a standard Docsify 5 site)

## Changes in this fork

This fork adds Docsify 5 support, a highlight that follows the section being read, a menu for phones and several fixes to the original plugin:

- **Fixed:** the plugin works on standard Docsify 5 sites, where the original stops with an error as the page loads.
- **Fixed:** heading selectors with multiple comma-separated levels (e.g. the default `h1, h2`) weren't properly scoped to `scope`, so heading levels after the first could match elsewhere on the page.
- **Fixed:** the mobile layout forced the ToC (and page) to a fixed pixel width, which could force horizontal scrolling / a zoomed-out layout on narrow phone viewports.
- **Fixed:** a couple of edge cases in the list-building code that could throw when jumping between heading levels.
- **Added:** on mobile, the ToC is now a collapsible "On this page" accordion instead of an always-open list, so it no longer pushes page content down by a full screen's height before a reader reaches the article.
- **Added:** the section being read is highlighted as the page scrolls, while the ToC is beside the page.
- **Changed:** titles inside cards (`class="card"`) are left out, and pages with fewer than three headings to list no longer show a ToC.
- **Changed:** text beside the ToC keeps to the site's own maximum width (`--content-max-width`).

Updates in this fork built by Paul Hibbitts and Claude Code.

## To use

Download `dist/toc.css` and `dist/toc.js` from this repo and copy them into your own site (e.g. `assets/vendor/docsify-toc/`), then reference them with relative paths:
```html
<link rel="stylesheet" href="assets/vendor/docsify-toc/toc.css">
```
```html
<script src="assets/vendor/docsify-toc/toc.js"></script>
```

Load `toc.js` after your `window.$docsify` settings.

You'll need to manually re-copy the files whenever you want to pick up updates from this repo.

Add settings
```js
window.$docsify = {
  toc: {
    scope: '.markdown-section',
    headings: 'h1, h2, h3, h4, h5, h6',
    title: 'On this page',
  },
}
```

- `headings`: heading levels to list (default `h1, h2`)
- `title`: text above the ToC (default none; the phone menu then says "On this page")
- `scope`: the part of the page to look in (default `.markdown-section`)

To adjust the layout, set `--toc-width` (default 440px, minimum 340px) or `--content-max-width` in your site's CSS.
