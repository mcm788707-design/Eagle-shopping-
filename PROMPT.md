# Prompt: build the production version of Lakshmi Enterprises (copy everything below into an AI coding tool)

Build a complete, deployable e-commerce website for **Lakshmi Enterprises**, a Bengaluru building-material store with 60-minute delivery, modelled on home-run.co.

## Stack (all free tiers)
Next.js 14 (App Router, TypeScript, Tailwind), Supabase (Postgres, Auth, Storage, Row Level Security), Razorpay (UPI/cards) plus Cash on Delivery, deployed on Vercel. Use server actions or route handlers for all writes. Never expose the Supabase service key or Razorpay secret to the browser.

## Database (Supabase)
- `categories(id, name, slug, image_url, sort)`
- `products(id, category_id, name, slug, brand, price, mrp, bulk_price, bulk_qty, stock, tag, description, images text[], active, created_at)`
- `product_options(id, product_id, name, values text[])`
- `orders(id, code, user_id, name, phone, email, address, area, landmark, pincode, slot, payment_method, payment_status, subtotal, discount, delivery_fee, total, status, created_at)`
- `order_items(id, order_id, product_id, name, option_text, qty, unit_price)`
- `inquiries(id, name, phone, message, read, created_at)`
- `settings(key, value jsonb)` for store name, WhatsApp, free-delivery threshold, delivery fee, pincodes, coupon, homepage config
- RLS: public can read active products/categories/settings; anyone can insert orders and inquiries; only admin users (role claim) can update or delete anything.

## Customer pages
1. **Home**: announcement bar, hero banner (title, colour, image from settings), category grid with photos, "Deals Of The Week" (top discounts), "Newly Launched", app and "100% Original" banners, footer.
2. **Shop** (`/shop`, `/shop/[category]`): category sidebar, filters (brand, price range, in stock), sort (relevance, price, discount, name), product count, load more, search (`/shop?q=`).
3. **Product page** (`/product/[slug]`): image gallery with thumbnails, price, MRP, percentage saved, bulk-price table, option chips (e.g. coil size, thickness, colour), stock status, quantity stepper, Add to cart, Buy now, pincode delivery check, highlights, description, returns policy, related products.
4. **Cart** (`/cart`): line items with images, options, quantity, remove; free-delivery progress bar; coupon; bulk price applied automatically; bill summary.
5. **Checkout** (`/checkout`): contact, address, pincode serviceability check, delivery slot, payment (COD or Razorpay). Validate server-side (stock, prices, pincode, coupon). Decrease stock transactionally.
6. **Order confirmation** (`/order/[code]`) with status timeline, plus "My orders" for logged-in users. Login with phone OTP.
7. **Contact** form saved to `inquiries`; info pages (About, FAQ, Refund, Shipping, Privacy, Terms).
- Logo and company name always link to Home. Header shows delivery pincode, search, cart count, account, and the category mega-menu (Civil & Interiors, Furniture & Architectural Hardware, Electrical, Plumbing Sanitary & Bath, New Launches, Tools & Resources) on every page.

## Admin panel (`/admin`, protected by Supabase Auth, admin role only)
Top navigation: Dashboard, Products, Categories, Orders, Inquiries, Home page, Settings, plus View store and Log out.
- **Dashboard**: orders, new orders, revenue, product count, low stock (<10), inquiries (new), recent orders and recent inquiries.
- **Products**: table with search; add, edit, delete; fields for name, category, brand, price, MRP, bulk price and quantity, stock, tag, description, options, multiple image uploads (Supabase Storage); active toggle; CSV import and export.
- **Categories**: add, edit, delete, reorder, upload image.
- **Orders**: list with filters, view details, change status (New, Packed, Out for delivery, Delivered, Cancelled), print invoice, restock on cancel.
- **Inquiries**: mark read or unread, reply on WhatsApp, delete.
- **Home page**: edit announcement bar, banner title, colour and image, section titles, show or hide sections, and featured categories.
- **Settings**: store name, address, WhatsApp number, free-delivery threshold, delivery fee, serviceable pincodes, coupon code and percent, admin users.

## Quality requirements
Mobile-first and responsive; Lighthouse performance 90+ (Next/Image, lazy loading, ISR for catalogue pages); accessible forms with inline validation; SEO metadata and JSON-LD product schema; no console errors; loading and empty states everywhere; sensible error messages.

## Deliverables
Full source code, SQL migration and seed script (19 categories and 18 sample products), `.env.example`, and step-by-step free deployment instructions for Supabase and Vercel. Test checkout, stock changes and admin permissions before finishing.
