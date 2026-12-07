# Wholesale Trends Shopping — starter website

This folder contains the first responsive storefront draft and the user's supplied permanent logo and banner.

## Important before going live
This is a **visual/functional prototype**, not a production store yet. The current demo checkout stores orders only in the visitor's browser. It does not securely send orders to an owner dashboard. Customer accounts, secure admin login, cloud product/image management and real order storage require a backend. Do not accept real orders or collect customer personal information on this prototype until the backend is connected.

## Included now
- Responsive gold / black / cream storefront
- Supplied permanent logo and homepage banner
- Six bilingual category labels
- Product cards, search, cart and WhatsApp product links
- Checkout form draft with Pakistan delivery and Easypaisa advance instructions
- WhatsApp number: 03145530331
- Easypaisa account title: Samiyah
- Delivery advance: Rs. 250; remaining product amount COD

## Recommended free-tier production setup
Use Supabase for secure authentication, database and image storage, and Vercel for hosting. Both offer free tiers with limits and terms that can change.

### Database tables to create
1. `profiles`: `id` (auth user UUID), `display_name`, `role` (`customer` or `admin`)
2. `products`: `id`, `name_en`, `name_ur`, `description_en`, `description_ur`, `category`, `price`, `active`, `created_at`
3. `product_images`: `id`, `product_id`, `image_path`, `sort_order`
4. `orders`: `id`, `customer_id`, `customer_name`, `phone`, `city`, `address`, `items` (JSON), `product_total`, `delivery_advance` (default 250), `payment_status`, `order_status`, `created_at`

### Security requirements
- Enable Supabase Row Level Security on every table.
- Customers may read active products and their own orders only.
- Customers may create orders but cannot change order status or prices.
- Only the owner/admin role may create, edit or delete products and manage all orders.
- Never put the Supabase service-role key in browser code.
- Create the first admin account yourself; do not allow public admin registration.
- Validate the Rs. 250 delivery advance and product prices on the server/database, not only in the browser.

### Deployment
1. Create a Supabase project and configure the schema and policies above.
2. Connect authentication (email/password or phone OTP) and storage.
3. Connect this project to a Vercel account and deploy.
4. Add your admin account and upload products.
5. Test customer registration, checkout, image uploads, WhatsApp links and admin permissions before sharing the public URL.

The free hosting/database plans have quotas and may pause or restrict projects; check current provider terms before launch.
