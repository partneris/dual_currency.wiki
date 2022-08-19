## Short Description

This OpenCart extension will allow to show 2 currencies on any page - the store default currency and the alternate currency (in brackets), also on invoices and emails.
This extension is intended to support the OpneCart installations in countries that transition from their local currency to EURO. Usually, the requirement is to display both currencies during the transition time.


## Demonstration

Demo available:

* Frontend [here](https://opencartcart.com/pdcoc3/index.php?route=product/product&product_id=43)
* Backend [here](https://opencartcart.com/pdcoc3/admin/index.php?route=extension/module/dual_price)
    * Username: `demo`
    * Password: `demo`(without update permissions).


## Pre-Installation for OpenCart versions 1.5.x

* For OpenCart 1.5.x versions this extension requires VQMOD. You can download VQMOD here: [vqmod-2.4.1-opencart.zip](https://code.google.com/p/vqmod/downloads/detail?name=vqmod-2.4.1-opencart.zip&can=2&q=);
* Original and EUR currencies have to be installed.


## Installation And Setup For Opencart 3.x

1. Make a backup of store files and database before you install the module (just a healthy habit).
2. Go to admin `Extensions -> Extension Installer` and upload file _dual_price_oc3_v.x.x.x.ocmod.zip_.
3. Go to admin `Extensions -> Modifications` and click the Refresh button.
4. Go to admin <code><em>Extensions -> Extensions -> [Modules] -> Price Dual Currency</em></code> and click "<em>Install</em>".
5. Find "Price Dual Currency" and click "Edit".
6. <strong>A page will open with options you need to choose:</strong>
      Status: Enabled
      Additional currency: EUR
Then save changes by clicking "Save".

**Now you can use the module!**


### Checkout Screenshot


### Update "Venipak" destination addresses

![alt_text](https://partneris.lv/image/documentation/venipak-2x-3x/venipak-nr3.png)


1. Go to admin <code><em>Extensions->Extensions->[Shipping]->Venipak</em></code> and click "Edit" .
2. Click the button "Update addresses & Save". The list of available Venipak terminals will be updated from the link in URL to CSV file for import addresses (see Installation step 5).


## Extension upgrade



1. Install the new package following exactly the same steps described in the _Installation And Setup_ section above.

Release history



* 3.5.2: Apr 16, 2021: Initial version for Opencart 3.x


