---
name: sdp-products
description: Administer SDP product catalogs through Products MCP on the themes host. Use for product types, brands, categories, collections, media, variants, and creating or updating products. Do not use for cart, checkout, orders, reviews, customers, or storefront HTML.
---

# SDP Products

The user must already have an SDP account at https://sdp-platform.com. If OAuth fails, send them there to sign up or sign in first. Do not invent API keys.

Call `list_companies` first. Pass explicit `company_id` on every other tool.

Read `sdp://products/instructions` before creating or mutating catalog records. Do not invent product, type, brand, category, or collection ids.

## Images

Import a public image URL or complete a Cloudflare direct upload. Never send base64. Stage images with `staging_key`, then pass returned `upload_id` values as `image_upload_ids` on `create_product`.

## Variants

Use `save_product_variants` for several combinations (all or nothing) and `add_product_variant_options` to add a size or color. Never use `replace_product_type_custom_fields` just to add an option: fields sent without their `id` are recreated and existing variants lose them.

## Storefront

Website Builder only renders `{sdpGetProducts}` / `{sdpGetProduct}` pages. Link items to `/products/{$product->slug}`.

## Instruction reference

Read [references/instructions.md](references/instructions.md) for source-exported workflows and examples. Refresh the hosted instruction resource before mutations; it takes precedence over this bundled snapshot.

For brand, product category, product type, collection, or variant images, use `import_catalog_image_url` or the catalog direct-upload flow, then `attach_catalog_image` with the returned `file_id`. Upload completion alone does not attach the image.
