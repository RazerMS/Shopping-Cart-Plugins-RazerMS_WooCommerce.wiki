![Screenshot for WooCommerce Seamless Plugin](https://cloud.githubusercontent.com/assets/6263224/6680657/489316a2-cc95-11e4-8bf2-356b3c1f4526.jpg)

MOLPay Wordpress WooCommerce Plugin
=====================

MOLPay Plugin for Wordpress WooCommerce Shopping Cart developed by MOLPay technical team.


Supported version
-----------------

- WooCommerce version 3.x.x WP 4.x.x and above

- WooCommerce version 2.6.x WP 4.7.x and above

- WooCommerce version 2.3.x WP 4.1.x and above

- WooCommerce version 2.2.x WP 4.0.x and above

- WooCommerce version 2.1.x WP 3.8.x and above

Notes
-----

MOLPay Sdn. Bhd. is not responsible for any problems that might arise from the use of this module. 
Use at your own risk. Please backup any critical data before proceeding. For any query or 
assistance, please email support@molpay.com 

Downloads
---------
* [WooCommerce MOLPay Normal Plugin](https://github.com/MOLPay/WordPress_WooCommerce_WP-eCommerce_ClassiPress/blob/master/dist/WooCommerce/v2.7.x/v2.7.1/woocommerce_molpay_normal.zip?raw=true)

* [WooCommerce MOLPay Seamless Plugin](https://github.com/MOLPay/WordPress_WooCommerce_WP-eCommerce_ClassiPress/blob/master/dist/WooCommerce/v2.7.x/v2.7.1/woocommerce_molpay_seamless.zip?raw=true)

* [WooCommerce MOLPay Seamless Plugin for Sequential Order Numbers](https://github.com/MOLPay/WordPress_WooCommerce_WP-eCommerce_ClassiPress/blob/master/dist/WooCommerce/v2.6.x/v2.6.0/woocommerce_molpay_seamless_for_sequential_order_numbers.zip?raw=true)

* [WooCommerce MOLPay Seamless Plugin for Sequential Order Numbers Pro](https://github.com/MOLPay/WordPress_WooCommerce_WP-eCommerce_ClassiPress/blob/master/dist/WooCommerce/v2.6.x/v2.6.0/woocommerce_molpay_seamless_for_sequential_order_numbers_pro.zip?raw=true)

Installations
-------------

1. Download the plugin. For sequential order numbers plugin, refer [additional installation](#additional-installation)

2. Now, login to your Wordpress backend dashboard, Navigate to Plugins menu.

3. Click on the Add New plugins. Then, upload the downloaded plugin.

4. Once the plugin finish installing, Actived it.

5. Now, navigate to WooCommerce > Settings > Payment Gateways/Checkout.

6. Click on the Payment Gateways | `MOLPay`, fill up the required MOLPay plugin admin configuration setting such as Merchant ID, Verify Key, Secret Key, and Account Type.

7. Enable/Configure the other setting like `Ordering Plugins`, `Payment Title`, `Channel` if required. 

   <sub>`Ordering Plugins`, `Payment Title` only supported in: </sub>

   <sub>1. Normal plugins v2.7.0 and later version. </sub>

   <sub>2. Seamless plugins v2.7.0 and later version.</sub>

8. Save the configuration setting.

9. Log into [MOLPay Merchant Portal](https://portal.molpay.com), click Transaction > Transaction Settings > End Point Setting.

10. Fill in Callback URL with your shopping cart URL.

   ``Return URL : http://shoppingcarturl/?wc-api=WC_Molpay_Gateway``
  
   ``Notification URL : http://shoppingcarturl/?wc-api=WC_Molpay_Gateway`` 

   ``Callback URL : http://shoppingcarturl/?wc-api=WC_Molpay_Gateway`` 
  
*Replace `shoppingcarturl` with your shoppingcart domain

11. Inform support team to enable `BLOCK DUPLICATE ORDER ID` to prevent buyer making unnecessary payment.

Additional installation
-------------

1. The following steps is for user who want to use MOLPay Plugin for Sequential Order Numbers & Sequential Order Numbers Pro.

2. Download WooCommerce Sequential Order Numbers plugin / WooCommerce Sequential Order Numbers Pro plugin

3. Login to your Wordpress WooCommerce backend dashboard, Navigate to Plugins menu.

4. Once the plugin finish installing, Actived it.

**Download Link** 

[WooCommerce Sequential Order Numbers Plugin](https://wordpress.org/plugins/woocommerce-sequential-order-numbers/)

[WooCommerce Sequential Order Numbers Pro Plugin](https://woocommerce.com/products/sequential-order-numbers-pro/)

Contribution
------------

You can contribute to this plugin by sending the pull request to this repository.


Issues
------------

Submit issue to this [repository](https://github.com/MOLPay/WordPress_WooCommerce_WP-eCommerce_ClassiPress/issues) or email to our support@molpay.com


Support
-------

Merchant Technical Support / Customer Care : support@molpay.com <br>
Sales/Reseller Enquiry : sales@molpay.com <br>
Marketing Campaign : marketing@molpay.com <br>
Channel/Partner Enquiry : channel@molpay.com <br>
Media Contact : media@molpay.com <br>
R&D and Tech-related Suggestion : technical@molpay.com <br>
Abuse Reporting : abuse@molpay.com