# WooCommerce Color Swatch Plugin

A lightweight WooCommerce plugin that lets store owners assign a color to each
`pa_color` attribute term and shows those colors as clickable swatches on the
product page, instead of the default variation dropdown.

## Features

- **Color picker in wp-admin** — when you add or edit a color attribute term
  (Products → Attributes → Color), a WordPress color picker field lets you set
  the exact hex color for that term.
- **Color preview column** — the color terms list shows a small preview swatch
  next to each term, so you can see every assigned color at a glance.
- **Swatches on the product page** — for variable products using the
  `pa_color` attribute, the dropdown is replaced with color swatches. Clicking
  a swatch selects that variation and triggers WooCommerce's normal variation
  change handling (price, stock, image updates).
- **Reset support** — clearing the selection with WooCommerce's "Clear"
  (reset variations) link also clears the selected swatch highlight.
- **No settings page** — install, activate, set colors on your attribute
  terms, done.

## Requirements

- WordPress 5.8 or newer
- WooCommerce 6.0 or newer
- PHP 7.4 or newer
- A global product attribute with the slug `color` (taxonomy `pa_color`),
  used for variations on variable products

## Installation

1. Download this repository as a ZIP, or clone it into
   `wp-content/plugins/woocommerce-color-swatch-plugin`.
2. In wp-admin, go to **Plugins → Installed Plugins** and activate
   **Color Picker Plugin**.
3. Go to **Products → Attributes**, make sure a **Color** attribute exists,
   then open **Configure terms**.
4. Add or edit each color term and pick its color with the color picker.
5. On a variable product, add the Color attribute for variations as usual.
   The product page will now show swatches instead of the dropdown.

## How it works

- The chosen hex color is stored as term meta (`color`) on each `pa_color`
  term, sanitized with `sanitize_hex_color()`.
- On the product page, the plugin hooks into
  `woocommerce_dropdown_variation_attribute_options_html` to render a swatch
  list under the variation dropdown, then hides the dropdown with jQuery and
  syncs swatch clicks back to the underlying `<select>`, so WooCommerce's own
  variation logic keeps working unchanged.
- Swatch styling lives in `css/variation-swatches.css` and can be overridden
  from your theme.

## FAQ

**The swatches don't show. What should I check?**
Make sure the attribute slug is exactly `color` (taxonomy `pa_color`), the
product is a variable product, and the Color attribute is enabled for
variations with terms assigned.

**A swatch shows no color.**
That term probably has no color saved yet. Edit the term under
Products → Attributes → Color → Configure terms and pick a color.

**Does it work with other attributes, like size?**
Not currently — it targets `pa_color` only, which keeps it small and fast.

## Changelog

### 1.1.0
- Security hardening: escape all color/term output with `esc_attr()` and
  `esc_html_e()`, unslash and sanitize request values, and skip saving when
  the submitted value is not a valid hex color.
- Guard against missing attribute terms when rendering swatches.
- Add direct-access protection (`ABSPATH` check) and complete plugin headers
  (text domain, WordPress/PHP/WooCommerce requirements).
- Version the enqueued swatch stylesheet for cache busting.
- Full README with installation and usage documentation.

### 1.0.0
- Initial release: color picker for `pa_color` terms, admin preview column,
  and front-end color swatches for variable products.

## License

GPL-2.0-or-later. See https://www.gnu.org/licenses/gpl-2.0.txt
