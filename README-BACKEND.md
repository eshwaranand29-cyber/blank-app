# Divya Kovil platform backend

Includes PostgreSQL-backed accounts, saved deities/private prayer notes, temple applications and manual admin verification, admin overview/audit, and Razorpay order creation/signature verification for platform products. Donations are not accepted or pooled.

## Render environment
DATABASE_URL (Postgres internal URL)
JWT_SECRET (random secret, 32+ bytes)
ALLOWED_ORIGINS (comma-separated approved site origins)
ADMIN_BOOTSTRAP_SECRET (one-time secret; remove immediately after creating first admin)
PAYMENT_ENABLED=false initially
RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET, RAZORPAY_WEBHOOK_SECRET (only after merchant onboarding/legal review)

POST /api/admin/bootstrap JSON: {secret,email,name,password}; password >=14 chars. Remove ADMIN_BOOTSTRAP_SECRET after success.

Only set PAYMENT_ENABLED=true after business operator, merchant account, product terms, refund policy, tax treatment and provider approval are verified. Checkout is for platform products only, not temple donations. Never put secret keys in frontend or chat.

Local: npm install && npm start
