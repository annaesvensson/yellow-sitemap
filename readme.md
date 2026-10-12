# Sitemap 1.0.4

Sitemap with all pages. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to install an extension

[Download ZIP file](https://github.com/annaesvensson/yellow-sitemap/archive/refs/heads/main.zip) and copy it into your `system/extensions` folder. [Learn more about extensions](https://github.com/annaesvensson/yellow-update).

## How to use a sitemap

The sitemap is available as `http://website/sitemap/` and `http://website/sitemap.xml`. The first link is a human readable sitemap and the second link is a machine readable sitemap, to inform search engines what's available for indexing. It's an overview of the entire website, only visible pages are included.

If you don't want that a page is visible, set `Status: unlisted` in the [page settings](https://github.com/annaesvensson/yellow-core#settings-page) at the top of a page.

## How to customise a sitemap

You can customise the appearance of your website with HTML and CSS. The HTML for the human readable sitemap can be customised in file `system/layouts/sitemap.html`, the CSS can be customised in the current theme. [Learn more about HTML and CSS](https://datenstrom.se/yellow/help/how-to-customise-html-and-css).

## Examples

Content file with link to sitemap:

    ---
    Title: Example page
    ---
    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut 
    labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris 
    nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit 
    esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt 
    in culpa qui officia deserunt mollit anim id est laborum.
    
    [See all pages](/sitemap/).

Content file with unlisted page:

    ---
    Title: Unlisted page
    Status: unlisted
    ---
    This page is not visible in the sitemap.

## Settings

The following settings can be configured in file `system/extensions/yellow-system.ini`:

`SitemapXmlLocation` = sitemap location as machine readable XML format  
`SitemapXmlMultiLanguage` = one machine readable sitemap for multi language websites, 1 or 0  
`SitemapPaginationLimit` = number of entries to show per page, 0 for unlimited  

The following files can be customised:

`system/layouts/sitemap.html` = layout file for human readable sitemap  

Do you have questions? [Get help](https://datenstrom.se/yellow/help/).
