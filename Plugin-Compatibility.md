# Compatibility with Third Party Extensions

It is impossible for Star to guarantee perfect compatibility with all third party plugins that may extend WordPress or WooCommerce features. In particular additional data that is added to an order or order item will not always show up on the printed ticket.

This page is used to track the known compatibility status of third party plugins, it is created based on both developer testing, and community feedback.
To report the compatibility status of a plugin that you are using, please use the [Discussion](https://github.com/star-micronics/star-cloudprnt-for-woocommerce/discussions) pages.

Plugin Name<br/> and Link  | Tested<br/>Version  | Star Tested<br/>Version | Compatibility<br/>Status | Notes
---------------------------|---------------------|-------------------------|--------------------------|--------------------------
[WooCommerce Product Add-ons](https://woocommerce.com/products/product-add-ons/) | 3.0.33 | 2.0.0 | ✔️ working | Automatically supported as the plugin generates suitable order item metadata.
[Tipping for WooCommerce](https://woocommerce.com/products/tipping-for-woocommerce/) | 1.0.6 | 2.0.3 | ✔️ working | Built-in support to the Star plugin, prints "_wpslash_tip" field as "Tip" in the totals area.
[Delivery & Pickup Date Time for WooCommerce](https://en-gb.wordpress.org/plugins/woo-delivery/) | 1.2.83<br/>(free) | 2.0.0 | ✔️ working | Automatic support via order meta data. Requires "_Print additional order meta-data, such as custom fields._" option to be enabled in Star plugin.<br/>Free version tested.
[WooCommerce Checkout Add-ons](https://woocommerce.com/products/woocommerce-checkout-add-ons/) | Unknown | 2.0.3 | ❌ Not working | According to the [developer docs](https://woocommerce.com/products/product-add-ons/) add-ons appear to be registered as standard additional order fees. Expected to work from version 2.1 onwards.
[Order Tip for WooCommerce](https://wordpress.org/plugins/order-tip-woo/) | 1.1.2 | 2.0.3 | ❌ Not working | According to documentation, tip is added as a standard fee to the order, so this is expected to work from version 2.1 onwards.
[Food Store](https://wordpress.org/plugins/food-store/)| | | Not tested yet | To be tested when 2.1 release is ready
