### A rough outline of resources to expose

- [x] Core / Stores ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/miscellaneous/store.list.html))
- [ ] Core / Magento info ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/miscellaneous/magento.info.html))
- [ ] Core / Notification Inbox
- [ ] Core / Translations
- [x] Core / URL Rewrites (incomplete)
- [x] Catalog / Category ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogCategory/catalogCategory.html))
- [x] Catalog / Category Tree ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogCategory/catalog_category.tree.html))
- [x] Catalog / Category Products ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogCategory/catalog_category.assignedProducts.html), ~~[REST](http://devdocs.magento.com/guides/m1x/api/rest/Resources/Products/products.html#RESTAPI-Resource-Products-HTTPMethod-GET-products-categoryid--id) but not for anchored categories~~)
- [x] Catalog / Products ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogProduct/catalogProduct.html), ~~[REST](http://devdocs.magento.com/guides/m1x/api/rest/Resources/Products/products.html)~~)
- [x] Catalog / Product Images ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogProductAttributeMedia/productImages.html), [REST](http://devdocs.magento.com/guides/m1x/api/rest/Resources/Products/product_images.html))
- [ ] Catalog / Product Attributes ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogProductAttribute/catalogProductAttribute.html))
- [x] Catalog / Product Custom Options ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogProductCustomOption/catalogProductCustomOption.html))
- [ ] Catalog / Product Downloadable Links ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogProductDownloadableLink/catalogProductDownloadableLink.html))
- [x] Catalog / Product Relations ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogProductLink/catalogProductLink.html))
- [x] Catalog / Product Reviews
- [ ] Catalog / Product Tags ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalog/catalogProductTag/catalogProductTag.html))
- [ ] Catalog / Products / Compare
- [ ] Catalog / Products / Wishlist
- [ ] Catalog / Search Terms
- [x] Cart ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/checkout/cart/cart.html), [REST](https://github.com/AOEpeople/Aoe_CartApi) but incomplete?)
- [ ] Cart Coupons ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/checkout/cartCoupon/cartCoupon.html))
- [ ] Checkout ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/checkout/cart/cart.order.html))
- [x] CMS Blocks
- [x] CMS Pages
- [ ] Contact Us
- [x] Customers ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/customer/customer.html), [REST](http://devdocs.magento.com/guides/m1x/api/rest/Resources/resource_customers.html))
- [x] Customers / Address ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/customer/customerAddress/customerAddress.html), [REST](http://devdocs.magento.com/guides/m1x/api/rest/Resources/resource_customer_addresses.html))
- [ ] Customers / Groups ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/customer/customer_group.html))
- [ ] Directory of countries and regions ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/directory/directory.html), [tutorial](https://github.com/clockworkgeek/Magento-Extra-RESTful/wiki/How-to-add-a-resource-to-REST-API))
- [x] Inventory ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/catalogInventory/Inventory.html), [REST](http://devdocs.magento.com/guides/m1x/api/rest/Resources/inventory.html))
- [ ] Newsletters
- [ ] Reports
- [x] Sales Orders ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/sales/salesOrder/salesOrder.html), [REST](http://devdocs.magento.com/guides/m1x/api/rest/Resources/Orders/sales_orders.html))
- [ ] Sales Orders / Credit Memos ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/sales/salesOrderCreditMemo/salesOrderCreditMemo.html))
- [ ] Sales Orders / Invoice ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/sales/salesOrderInvoice/salesOrderInvoice.html))
- [ ] Sales Orders / Shipments ([SOAP](http://devdocs.magento.com/guides/m1x/api/soap/sales/salesOrderShipment/salesOrderShipment.html))

### More features to think about
- [x] **Documentation**
- [x] **Caching**  
At minimum there should be one of `ETag` or `Last-Modified` header.  Also `Cache-Control: public` for not-so-dynamic shared resources such as Catalog data.  Cart data is private and dynamic so definitely no caching there.  Customer orders are private but mostly static so can be cached.  Web server and client handle negotiation between them but Apache still calls PHP then possibly discards the body, we can save some processing by checking conditional headers too.
- [x] **composer.json**
- **Wrap Api resources as Api2 resources**  
Use SOAP code but not require SOAP permissions and get some validation for free.
- **Multi-calls**  
Probably for admin only.
- **Internationalisation**  
Mostly for admins' benefit but also for error messages.
- [x] **Flat tables**  
Currently only for categories and products.  Need to restrict attributes used.
- [x] **Link header for pagination**  
[RFC5988](https://tools.ietf.org/html/rfc5988)  
[Example](https://developer.github.com/v3/#pagination)
- **Catalog search**  
Different from merely querying a product list, multiple fields are covered and there is a fulltext index involved.  Searching creates statistics.
- [x] **Customer ID**  
How does each customer know who they are?
- **Split into more projects**  
Maybe there are too many resources.  Maybe devs don't want to install all at once.
- **Sandbox mode**
- **Cache and Index Management**

## Bookmarks
- <https://github.com/Vinai/VinaiKopp_Api2SessionAuthAdapter>  
Customer session acts as authentication
- <https://github.com/ExtensionsStore/Restension>  
2-legged OAuth
- <https://github.com/AOEpeople/Aoe_CartApi>  
Cart resource
- <https://github.com/AOEpeople/Aoe_Api2>  
Customer login