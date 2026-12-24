---
name: woocommerce-extension-development
description: Builds and reviews WooCommerce extensions that use WooCommerce's own APIs - declares HPOS compatibility, uses CRUD classes instead of post meta or SQL, hooks both classic and block checkout, sanitizes, escapes and nonce-checks every input, puts settings in WooCommerce tabs, and runs PHPStan with WordPress/WooCommerce stubs and unit tests. Use when the user asks to "build a WooCommerce plugin", "add a checkout field", "make our plugin HPOS compatible" or "review this WooCommerce extension".
---

# WooCommerce extension development

Use this for WordPress plugins that extend WooCommerce.

## 1. Detect versions and storage

- Plugin header: `WC requires at least`, `WC tested up to`, `Requires PHP`, `Requires Plugins: woocommerce` (WordPress 6.5+).
- Installed WooCommerce and PHP: `wp plugin get woocommerce --field=version`, `wp eval 'echo PHP_VERSION;'` (WP-CLI), or ask.
- HPOS (High-Performance Order Storage): `wp option get woocommerce_custom_orders_table_enabled` (`yes` = HPOS authoritative), or in code `\Automattic\WooCommerce\Utilities\OrderUtil::custom_orders_table_usage_is_enabled()`.

## 2. Declare compatibility

In the main plugin file:

```php
add_action( 'before_woocommerce_init', function () {
    if ( class_exists( \Automattic\WooCommerce\Utilities\FeaturesUtil::class ) ) {
        \Automattic\WooCommerce\Utilities\FeaturesUtil::declare_compatibility( 'custom_order_tables', __FILE__, true );
        \Automattic\WooCommerce\Utilities\FeaturesUtil::declare_compatibility( 'cart_checkout_blocks', __FILE__, true );
    }
} );
```
Declare `true` only after the code is actually compatible.

## 3. Data access through CRUD

- Orders: `wc_get_order( $id )`, `$order->get_meta( '_my_key' )`, `$order->update_meta_data( '_my_key', $v )`, `$order->save()`. Query with `wc_get_orders( [ 'status' => 'processing', 'limit' => 50 ] )`.
- Products: `wc_get_product()`, `$product->get_price()`, `$product->set_*()` then `save()`.
- Customers: `new WC_Customer( $user_id )`.
- Never `get_post_meta` / `update_post_meta` / `WP_Query` on `shop_order`, or direct SQL on `wp_posts` / `wp_wc_orders` for orders: it breaks under HPOS and sync.
- Order admin screen hooks: with HPOS the screen id is `wc_get_page_screen_id( 'shop-order' )`; meta boxes added for that screen work in both modes.

## 4. Hooks: classic and block checkout

- Classic checkout: `woocommerce_checkout_fields` / `woocommerce_after_order_notes` to add fields, `woocommerce_checkout_process` to validate, `woocommerce_checkout_create_order` (receives `$order`, `$data`) to save.
- Block checkout (Cart and Checkout blocks, default for new stores since WooCommerce 8.3): classic PHP field hooks do not run. Use the Additional Checkout Fields API `woocommerce_register_additional_checkout_field()` (WooCommerce 8.9+), Store API extension (`woocommerce_store_api_register_endpoint_data`), and `woocommerce_store_api_checkout_update_order_from_request` to save.
- Order lifecycle: `woocommerce_order_status_changed`, `woocommerce_payment_complete`, `woocommerce_new_order`.
- Test both a classic-shortcode checkout page (`[woocommerce_checkout]`) and the block checkout.

## 5. Security (WordPress plugin rules)

- Every form and AJAX/REST write: nonce (`wp_nonce_field` + `check_admin_referer`, `check_ajax_referer`, REST `permission_callback`) and a capability check (`current_user_can( 'manage_woocommerce' )` or `edit_shop_orders`).
- Sanitize input: `sanitize_text_field( wp_unslash( $_POST['x'] ) )`, `absint`, `wc_clean`, `sanitize_email`.
- Escape output late: `esc_html`, `esc_attr`, `esc_url`, `wp_kses_post`.
- SQL only via `$wpdb->prepare()` (for plugin-own tables).
- No `eval`, no remote code loading; enqueue assets with `wp_enqueue_script` / `wp_enqueue_style`.

## 6. Settings placement

Add settings under WooCommerce's tabs, not a top-level menu:
- A section on an existing tab: filters `woocommerce_get_sections_<tab>` and `woocommerce_get_settings_<tab>`.
- A new tab: extend `WC_Settings_Page` and add via `woocommerce_get_settings_pages`.
- Payment or shipping methods: extend `WC_Payment_Gateway` / `WC_Shipping_Method` (they get their own settings screens).

## 7. Static analysis and tests

```sh
composer require --dev phpstan/phpstan szepeviktor/phpstan-wordpress php-stubs/woocommerce-stubs
vendor/bin/phpstan analyse --level 5 src
```
with `phpstan.neon` including `vendor/szepeviktor/phpstan-wordpress/extension.neon` and `scanFiles: [vendor/php-stubs/woocommerce-stubs/woocommerce-stubs.php]`. Also `vendor/bin/phpcs --standard=WordPress` if `wp-coding-standards/wpcs` is set up.

Unit/integration tests: scaffold with `wp scaffold plugin-tests <slug>` (WordPress test suite), and load WooCommerce in the bootstrap from a WooCommerce source checkout's test framework (`tests/legacy/bootstrap.php`, providing `WC_Unit_Test_Case` and helpers like `WC_Helper_Order::create_order()`). Run tests with HPOS on and off where the plugin touches orders. A local site: `wp-env` (`@wordpress/env`) with WooCommerce in `.wp-env.json`.

## Output

```
WooCommerce <ver>, PHP <ver>, HPOS: on/off; declared: custom_order_tables=<bool>, cart_checkout_blocks=<bool>
| File | Change | Hooks used |
|---|---|---|
Checkout coverage: classic <tested/not>, blocks <tested/not>
Security: nonces <ok>, capabilities <ok>, sanitize/escape <ok/findings>
PHPStan level <n>: <errors>; tests: <result> (HPOS on / off)
HPOS note: <data access paths checked; any remaining post-meta use>
```
