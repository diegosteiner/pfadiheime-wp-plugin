=== Pfadiheime ===
Contributors: pfadiheime
Tags: calendar, iframe, embed, blocks, pfadiheime
Requires at least: 6.1
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.5
License: MIT
License URI: https://opensource.org/licenses/MIT
Source Code Repository: https://github.com/diegosteiner/pfadiheime-wp-plugin/

Gutenberg blocks for the Pfadiheim-Verzeichnis. Ships with a calendar embed block; more blocks can be added.

== Description ==

This plugin provides Gutenberg blocks for the Pfadiheim-Verzeichnis. Each block
lives in its own folder under `build/` and is auto-registered.

= Calendar block =

Embeds a calendar as an iframe. Each calendar is identified by an ID that is
inserted into a URL template. Place it with the "Calendar" block or the
`[pfadiheime_calendar]` shortcode, and set the locale, month count and iframe
size in the block sidebar (or as shortcode attributes).

== Source Code ==

The source code for this plugin is publicly available at: https://github.com/diegosteiner/pfadiheime-wp-plugin/

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/pfadiheime/`, or install the
   zip via Plugins → Add New → Upload Plugin.
2. Activate "Pfadiheime" through the Plugins screen in WordPress.
3. Add the "Calendar" block to a page, or use the `[pfadiheime_calendar]`
   shortcode.
4. Optionally set the `PFADIHEIME_CALENDAR_TEMPLATE_URL` environment variable to
   override the default calendar URL template (see Configuration).

== Configuration ==

The URL template is read from the `PFADIHEIME_CALENDAR_TEMPLATE_URL` environment
variable. When unset, it defaults to:

`https://pfadiheime.ch/{locale}/cottages/{id}/occupancies/calendar?months={months}`

Placeholders replaced when building the iframe URL:

* `{id}` — the calendar ID.
* `{locale}` — the chosen locale (`de`, `fr` or `it`).
* `{months}` — the number of months to display.

= Calendar shortcode =

`[pfadiheime_calendar id="123" locale="de" months="12" width="100%" height="600"]`

* `id` — the calendar ID (required).
* `locale` — `de`, `fr` or `it`. Invalid values fall back to `de`. Default `de`.
* `months` — number of months to display (integer, minimum 1). Default `12`.
* `width` — CSS width, e.g. `100%` or `800`. Default `100%`.
* `height` — CSS height, e.g. `600` or `75vh`. Default `600`.

== Build == 

The plugin uses the official WordPress scripts to build the minified JavaScript.
Run `npm run build` to build the block assets into the `build/` folder.

== Adding a new block ==

Create a folder under `src/<block-name>/` with its own `block.json` (and a
`render.php` for dynamic blocks). Run `npm run build`; the plugin auto-registers
every block found in `build/`. Note: `build/` is generated (not committed), so
run `npm install && npm run build` after checkout.


== Changelog ==

= 1.0.0 =
* Initial release: Pfadiheime plugin with the "Calendar" block and shortcode.

= 1.0.1 =
* Tested with WordPress 7.0

= 1.0.2 =
* Fix automated review issues

= 1.0.3 =
* Add public repo url

= 1.0.4 =
* Tested with WordPress 7.1

= 1.0.5 =
* Update WordPress development dependencies for WordPress 7.2.
* Tested with WordPress 7.2.
