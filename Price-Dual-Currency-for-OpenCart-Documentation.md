## Short Description

This OpenCart extension will allow to show 2 currencies on any page - the store default currency and the alternate currency (in brackets), also on invoices and emails.

This extension is intended to support the OpneCart installations in countries that transition from their local currency to EURO. Usually, the requirement is to display both currencies during the transition time.


## Demonstration

Demo available:

* Frontend [here](https://opencartcart.com/pdcoc3/index.php?route=product/product&product_id=43)
* Backend [here](https://opencartcart.com/pdcoc3/admin/index.php?route=extension/module/dual_price)
    * Username: `demo`
    * Password: `demo`(without update permissions).

## Installation And Setup for OpenCart 2.3.x and 3.x

1. Make a backup of store files and database before you install the module (just a healthy habit).
2. Go to admin `Extensions -> Extension Installer` and upload file _dual_price_oc3_v.x.x.x.ocmod.zip_.
3. Go to admin `Extensions -> Modifications` and click the Refresh button.
4. Go to admin <code><em>Extensions -> Extensions -> [Modules] -> Price Dual Currency</em></code> and click "<em>Install</em>".
5. Find "Price Dual Currency" and click "Edit".
6. A page will open with options you need to choose:
     * Status: `Enabled`
     * Additional currency: `EUR`
     * CSS: (if you want to make a different styling for your additional currency)

     Add your styling code like this:

    ```
    span.alt-price {
     font-size: 12px;
    }
    ```

   Then save changes by clicking "Save".

7. Make sure that you have disabled automatic currency updates. 

Go to `System` → `Settings` → `Edit` (your store), then open Local tab 

And set Auto Update Currency to: `No`

**Now you can use the module!**


### S Screenshot


### Update "Venipak" destination addresses

[![alt_text](https://partneris.lv/image/data/button/buy-this-extension-button.png "Buy This Extension by Partneris")](https://partneris.lv/price-dual-currency-display-extension-for-opencart)
&emsp;
[![alt_text](https://partneris.lv/image/data/button/website-development-button.png "Website Development by Partneris")](https://partneris.lv/price-dual-currency-display-extension-for-opencart)

![alt_text](https://partneris.lv/image/data/partneris-logo/partneris-logo-icon-200px.png)


<a href="https://www.freecodecamp.org/" target="_blank">freeCodeCamp</a>
<a href="https://www.freecodecamp.org/" target="_blank" rel="noopener noreferrer">freeCodeCamp</a>
