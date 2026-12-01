# SDP Products MCP

This server administers product catalogs. It does not operate carts, checkout, orders, reviews, customers, or storefront links.

Except for `list_companies`, every tool requires an explicit numeric `company_id`. Never infer a company from a previous call.

## Discover and read

```json
{"tool":"list_companies","arguments":{}}
{"tool":"list_products","arguments":{"company_id":42,"status":"active","search":"shirt","limit":25}}
{"tool":"get_product","arguments":{"company_id":42,"product_id":314}}
```

## Create with a public image

Importing without `product_id` stages the image. Supply its returned `upload_id` to `create_product`.

```json
{"tool":"import_product_image_url","arguments":{"company_id":42,"staging_key":"new-blue-shirt","url":"https://cdn.example.com/blue-shirt.jpg","is_default":true}}
{"tool":"create_product","arguments":{"company_id":42,"name":"Blue Shirt","sku":"SHIRT-BLUE","currency":"KES","price":2500,"image_upload_ids":["returned-upload-uuid"]}}
```

## Create with direct upload

```json
{"tool":"create_product_image_upload","arguments":{"company_id":42,"staging_key":"new-blue-shirt","name":"blue-shirt.jpg","mime_type":"image/jpeg","is_default":true}}
```

POST the binary file once to the returned `upload_url`, then call:

```json
{"tool":"complete_product_image_upload","arguments":{"company_id":42,"upload_id":"returned-upload-uuid"}}
```

Never send base64 through MCP.

## Update, variants, and taxonomies

```json
{"tool":"update_product","arguments":{"company_id":42,"product_id":314,"price":2750,"description":"Updated description"}}
{"tool":"create_product_variant","arguments":{"company_id":42,"product_id":314,"name":"Large","price":2850,"custom_field_values":[{"product_type_custom_field_id":8,"value":"L"}]}}
{"tool":"create_product_category","arguments":{"company_id":42,"name":"Clothing"}}
{"tool":"create_brand","arguments":{"company_id":42,"name":"SDP Apparel"}}
```

## Variants in bulk

A variant is one combination of the product type's variant fields (e.g. Color and Size) with its own price, stock and image. Work in this order:

1. `get_product_type`: find the field ids and their options. Fields must have `use_for_variants`.
2. Missing a size or color? `add_product_variant_options`. Do not use `replace_product_type_custom_fields` for that: it deletes fields you leave out and recreates those sent without their `id`, detaching existing variants.
3. `get_product`: see existing variants and image ids. Add missing photos to the product first, then reuse their ids as `image_file_id`; one image may serve every size of a color.
4. `save_product_variants`: create and update up to 200 rows; all are saved or none.

```json
{"tool":"add_product_variant_options","arguments":{"company_id":42,"product_type_id":7,"product_type_custom_field_id":8,"options":["43","44"]}}
{"tool":"save_product_variants","arguments":{"company_id":42,"product_id":314,"variants":[{"name":"Black / 42","price":5000,"stock_quantity":3,"image_file_id":880,"custom_field_values":[{"product_type_custom_field_id":7,"value":"#000000"},{"product_type_custom_field_id":8,"value":"42"}]},{"name":"Black / 43","price":5500,"stock_quantity":1,"image_file_id":880,"custom_field_values":[{"product_type_custom_field_id":7,"value":"#000000"},{"product_type_custom_field_id":8,"value":"43"}]}]}}
{"tool":"save_product_variants","arguments":{"company_id":42,"product_id":314,"variants":[{"variant_id":91,"price":4800},{"variant_id":92,"stock_quantity":10,"expected_stock_quantity":4}]}}
```

- Two variants cannot have the same combination. If products differ in something else (New / Used), make it a variant field.
- Give every variant of a product the same fields. Shoppers then choose Color, then Size; otherwise checkout lists the variants instead.
- Name variants that use a color field: carts and orders show the name, or the color code without one.
- Setting `stock_quantity` on an existing variant needs `expected_stock_quantity` and is refused if a sale changed the count. For deliveries use `adjust_product_stock`, which adds to the current count.

## Stock control

Stock control is off by default: such products are always purchasable and have no `stock_quantity`. Once `track_stock` is true, checkout reduces `stock_quantity` per unit sold, blocks orders beyond the available count, and cancelling or refunding an order returns its units. `list_products` and `get_product` return `in_stock` for every product, plus `stock_quantity` for stock-controlled ones.

```json
{"tool":"update_product","arguments":{"company_id":42,"product_id":314,"track_stock":true,"stock_quantity":20}}
{"tool":"adjust_product_stock","arguments":{"company_id":42,"product_id":314,"quantity":50,"note":"Delivery from supplier"}}
{"tool":"adjust_product_stock","arguments":{"company_id":42,"product_id":314,"quantity":-2,"note":"Damaged in storage"}}
{"tool":"adjust_product_stock","arguments":{"company_id":42,"product_id":314,"set_quantity":64,"note":"Stocktake"}}
{"tool":"update_product","arguments":{"company_id":42,"product_id":314,"track_stock":false}}
```

Products with variants keep stock per variant. Set a variant's count with `stock_quantity` on `create_product_variant` / `update_product_variant`, or pass `variant_id` to `adjust_product_stock`; the product's `stock_quantity` is then the variants' total and cannot be set directly. Each variant in `get_product` has `label`, `in_stock` and, when stock control is on, `stock_quantity`. Customers must pick a variant at checkout and pay that variant's price.

```json
{"tool":"adjust_product_stock","arguments":{"company_id":42,"product_id":314,"variant_id":91,"quantity":12,"note":"Restocked size L"}}
```

`adjust_product_stock` rejects products without stock control unless `enable_stock_control` is true, and never lets the count drop below zero.

## Catalog images (brand logos, category and product type covers)

`import_catalog_image_url` and `create_catalog_image_upload` + `complete_catalog_image_upload` produce an unattached `file_id`; nothing is visible on any record until `attach_catalog_image` is called. This same flow covers brands, product categories, product types, and product collections — one set of tools, no per-entity image tools. Products themselves keep their own dedicated gallery tools (import_product_image_url / create_product_image_upload / complete_product_image_upload) since they support multiple ordered images with list/update/reorder/delete.

```json
{"tool":"import_catalog_image_url","arguments":{"company_id":42,"url":"https://cdn.example.com/apparel-icon.png"}}
{"tool":"attach_catalog_image","arguments":{"company_id":42,"target_type":"product_type","target_id":7,"file_id":"returned-file-id"}}
```

For a direct upload instead of a public URL:

```json
{"tool":"create_catalog_image_upload","arguments":{"company_id":42,"name":"apparel-icon.jpg","mime_type":"image/jpeg"}}
```

POST the binary file once to the returned `upload_url`, then call `complete_catalog_image_upload` with the `upload_id` to get a `file_id`, then `attach_catalog_image` as above. `target_type` accepts `brand`, `product_category`, `product_type`, `product_collection`, or `product_variant`.

## Archive and restore

```json
{"tool":"archive_product","arguments":{"company_id":42,"product_id":314}}
{"tool":"restore_product","arguments":{"company_id":42,"product_id":314}}
```

Products are never permanently deleted. Variant, unused taxonomy, and media deletion tools are permanent.

## Common errors

- `stale_membership_version`: refresh the OAuth access token and retry.
- `permission_denied`: the company-local ecommerce user lacks the matching permission or has not opened Ecommerce from the dashboard.
- `ECOMMERCE_NOT_AVAILABLE`: Ecommerce is not enabled for the company yet. Enable it without the browser through Website Manager MCP: `enable_website_module` with `{"website_id":<company website>,"module":"ecommerce"}`, then retry. No reconnect is needed.

`list_companies` returns `module.enabled` / `module.ready` per company. When `ready` is true, continue directly; there is no need to open the dashboard.
- `validation_error`: inspect the structured field errors and retry with corrected arguments.
