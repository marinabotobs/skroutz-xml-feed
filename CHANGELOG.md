# Changelog

All notable changes for Skroutz.gr XML Feed for WooCommerce are listed here.

This changelog was generated from the repository commit history and the existing WordPress plugin readme. The repository does not have release tags, so older entries are grouped by the nearest stable tag/version note and by commit date.

## 170126 - 2017-01 to 2017-09

- 2017-09-12 `75af1e8` Fixed warning caused by invalid categories array during feed generation.
- 2017-09-12 `217d020` Saved generation logs at the end of the procedure to reduce database queries.
- 2017-07-02 `d0f3b9c` Added EAN support and related feed improvements.
- 2017-05-29 `02ff958` Added WooCommerce 3 compatibility work.
- 2017-03-08 `091005a` Removed the sales-price option from the product price mapping setting.
- 2017-02-21 `ee461e4`, `9fa5954` Added per-product availability controls.
- 2017-02-17 `f2cbb51` Fixed XML creation interval handling.
- 2017-02-17 `229c61e` Fixed metabox visibility for shop managers editing orders.
- 2017-01-25 `fd00513`, `cca1e5e` Implemented feed file compression.

## 2016

- 2016-09-04 `5a66fa2`, `1c3b8de` Added product exclusion by category and by tag.
- 2016-09-03 `d651889` Added an alert when the PHP `mbstring` extension is missing.
- 2016-08-29 `f3e1eb4` Fixed incorrect edit/view product links in error logs.
- 2016-08-29 `6e85264` Fixed log hide buttons after updating the log view.
- 2016-08-29 `17653c8`, `a2465eb` Generated the XML access variable with `wp_generate_password`.
- 2016-02-05 `9943945`, `3debdbc` Improved XML generation logs and log filtering.
- 2016-01-27 `e33f6cf` Added buttons to open the cached XML file and generation URL.
- 2016-01-27 `4960841` Added a `WPINC` execution guard.
- 2016-01-13 `603f986` Implemented generate-and-print XML behavior.
- 2016-01-13 `86f394b` Implemented the manual "generate now" action.
- 2016-01-13 `db12a9c` Added logger support.
- 2016-01-13 `819cf6e` Changed the XML generator option handling to object-based configuration.

## 151127 - 2015-11 to 2015-12

- 2015-12-28 `1465bb1`, `4669959` Added the new XML generator implementation.
- 2015-12-28 `6dddbd8` Moved feed generation internals to a new schema.
- 2015-11-28 `3795110` Fixed Greek attribute slugs by using `sanitize_title()` on attribute names.
- 2015-11-28 `6f0ad90` Added support for product taxonomy tree output.
- 2015-11-28 `2d92a68` Added filters to the generation log panel.
- 2015-11-27 `3f36ef5` Added support for larger product image sizes.

## 150804 - 2015-08 to 2015-10

- 2015-10-15 `b192e02` Made "Sales Price" the default price-with-VAT mapping so offers are included by default.
- 2015-09-17 `5b84832` Fixed option behavior when an attribute with ID `1` exists in the database.
- 2015-09-16 `4511546`, `96b394b` Improved the log panel presentation.
- 2015-09-12 `cb17e67` Fixed the AJAX response header.
- 2015-09-12 `e2d2083` Fixed generation variable value creation.
- 2015-09-12 `985c86b` Changed the internal namespace.
- 2015-09-12 `0395ec8` Added initial tests.
- 2015-09-11 `83f02f4` Introduced the new core.
- 2015-08-28 `d4e9184`, `3e6c9ff` Added diagnostics implementation.
- 2015-08-25 `a99420f` Fixed availability text for out-of-stock and backorder products.
- 2015-08-04 `d911a4e` Added new availability strings from Skroutz.gr.
- 2015-08-04 `874e2c6` Switched selected string functions to multibyte-safe versions.

## 150707 - 2015-07

- 2015-07-30 `1ede57a` Increased time and memory limits for larger feed generation runs.
- 2015-07-07 `8da728d` Added WooCommerce Brands Addon support.
- 2015-07-07 `cf61fb3` Applied a core maintenance bug fix.

## 150501 - 2015-05 to 2015-06

- 2015-06-14 `0f42422`, `667a814` Used taxonomy names instead of slugs in feed output.
- 2015-06-13 `bdfda4c` Retrieved product attributes through WooCommerce methods when attribute data is empty.
- 2015-06-13 `2e50867` Limited memory handling to the WordPress memory limit.
- 2015-05-21 `44f90bd` Cleared cache after product generation loop completion.
- 2015-05-20 `30cc4e4` Excluded unpublished products from the XML feed.
- 2015-05-20 `0320cc1`, `c039868` Fixed default availability options.
- 2015-05-11 `e18d8aa` Initial plugin import.
