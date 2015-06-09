## Requirement
ClassiPress Version 3.2.1

## Installation instruction
1. [Download] (https://github.com/MOLPay/WordPress/blob/master/dist/classipress.zip?raw=true) this plugins and extract/unzip the files.

1. Upload or copy those file and folder into your Wordpress root folder. (`wp-content` > `plugins` > paste here)

1. Please ensure the file permission is correct. It's recommended to CHMOD to 775. (Skip this if your Wordpress is not hosted not in UNIX environment).

1. Login as Classipress Admin, click to `Plugins` menu.

1. Find the Classipress MOLPay. Click on `"activate"` link to activate MOLPay Payment Gateway.

1. Then click the `Classipress` > `Gateway` on the left sidebar menu. You will see the activated payment gateway here display as a tab.

1. Click `MOLPay` tab to configure the MOLPay back-end configuration. Choose the option to enable/disable the gateway and fill in the Merchant ID and Verify Key field. If you ain't get it. Please contact our support.

1. Save the configuration. Then login to MOLPay merchant system. [MOLPay Merchant Login] (https://www.onlinepayment.com.my/MOLPay/)

1. Click on the `MERCHANT PROFILE` menu. Fill in Callback URL with your wordpress themes URL.

```Return URL: already set in scripts```

```Callback URL: http://xxxxxxxxxxxxxxx/dashboard/?mode=callback```

*Replace xxxxxxxxxxxxxxx with your wordpress themes domain

Save the configuration.

## Notes

* Please test with sandbox account first before using a real one
* If you encounter any problem, Submit an issued or mail to our support@molpay.com