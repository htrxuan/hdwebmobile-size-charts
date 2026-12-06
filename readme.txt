=== HDWebmobile Size Charts ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: size chart, size guide, sizing table, clothing size, fit guide
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add size charts to product categories with a per-product override, shown in a popup or tab on the product page as a clean, accessible text table.

== Description ==

HDWebmobile Size Charts lets you build size-guide tables (Size / Bust / Waist / Hips, or whatever columns you choose) and assign each one to one or more product categories. A "Size chart" disclosure appears automatically on matching product pages. Any individual product can override its category's chart from its own Product data panel.

= Key Features =
* Build any number of size charts with your own column headers and rows
* Assign a chart to one or more product categories
* Override the category default on any individual product
* No image upload, no JavaScript, no modal library -- a plain, accessible `<details>` disclosure
* Works on classic and block-based product templates

= Technical & Security Highlights =
* **Only shop managers can edit charts.**
* **Text only.** A chart is a table of text you type. There are no image uploads.
* **Every value checked.** Categories must exist and every cell is cleaned. Incomplete charts are skipped.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Charts are plain text tables only -- no image-based size charts in this version
* One chart per product (the most specific match: product override, then category)
* No per-variation charts (e.g. a different chart for a specific colour/size variation)

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-size-charts/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-size-charts/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-size-charts` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Size Charts** to build your first chart.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
It does not change the Cart or Checkout, so it works with either.

= Will it work with my theme? =
It works on classic and block-based product templates.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Build a chart =
On the Size Charts tab, name your chart, list your column headers (comma-separated), add rows (one per line, comma-separated cells), and tick the categories it should apply to.

= 2. Override on a single product =
On any product's Product data panel (General tab), pick a specific chart from the "Size chart" dropdown, or leave it on "Use category default".

= 3. Customers see it automatically =
A "Size chart" disclosure appears on the product page for any product with a matching chart.

== Screenshots ==

1. The Size Charts settings tab.
2. The size-chart disclosure on a product page.
3. The per-product chart override on the Product data panel.

== Changelog ==

= 1.0.0 =
* Initial release: category-assigned and per-product size charts, capability- and nonce-gated configuration, no image upload.
