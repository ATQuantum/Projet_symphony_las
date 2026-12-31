# Projet_symphony_las
1. Cash Register (Home Page — /cash/register)

The main checkout screen where sales happen:

Find products fast:
Scan barcode / SKU: Type or scan with a USB barcode reader and press Enter to instantly add 1 unit to the cart.
Search & filter: Filter the product list by name, barcode/SKU, or category.
Stock visibility: Out-of-stock products are blocked from being added and marked in red; low-stock products show an amber Low badge.
Manage the cart:
Choose how many units to add from the product list (prevented from exceeding available stock).
Edit any cart line's quantity directly (setting 0 removes the item) or click × to remove it.
Apply a cart-level discount (either a percentage % or a fixed $ amount).
Clear the entire cart in one click.
Live totals & taxes: Shows Subtotal, Discount (if applied), Tax (calculated per product's tax rate on the discounted amount), and Total.
Checkout:
Pick the Cashier and optionally a Customer (walk-in by default; returning customers earn 1 loyalty point per whole dollar spent).
Pick a Payment Method:
Cash: Enter cash tendered and see live Change due (or Short by…). Checkout blocks insufficient cash.
Card: Charges the exact total.
Mixed (Cash + Card): Enter the cash portion and see the remaining card balance (or change due).
Completing the sale automatically saves the sale, deducts product stock, logs the stock movement, awards loyalty points, clears the cart, and opens the sale summary.
2. Products (/product)

Manage the store's catalog and inventory levels:

Create, view, edit, and delete products (name, optional unique Barcode / SKU, category, price, tax rate %, stock quantity, and low-stock alert threshold).
Product list shows barcodes, tax rates, and Low / Out of stock badges.
Product detail page:
Adjust Stock form: Record a Restock (adds units), Shrinkage (subtracts units), or signed Adjustment with an optional staff member and note. Stock cannot drop below zero.
Stock Movement History: View the 20 most recent stock changes for that product (with a link to the full log).
Products that have already been sold or have stock movement history are protected from deletion so records stay intact.
3. Categories (/category)
Create, view, edit, and delete product categories.
Categories that still contain products cannot be deleted until those products are reassigned or removed.
4. Stock Log (/stock-movements)

A full audit trail of every inventory change across the store:

Automatically tracks Initial stock, Sales, Restocks, Refunds, Voids, Adjustments, and Shrinkage.
Shows timestamp, product link, reason badge, signed quantity change (+ / −), Balance After, linked sale # (if any), staff member, and note.
Filterable by Product and Reason.
5. Sales & Receipts (/sale)

Review completed transactions and handle returns:

Sales list: Sorted newest first, showing status badge (Completed, Partially refunded, Refunded, Voided), cashier, customer (linked), payment method, total, and refunded amount.
No manual editing/deleting of sales: Sales can only come from checkout so totals, taxes, and stock always match.
Sale detail page:
Full financial breakdown (subtotal, discount, tax, total, refunded amount, cash tendered, change given, and itemized lines).
Partial or full refunds: Enter refund quantities per line item, pick the staff member and optional reason, and process. Automatically restores stock, logs refund stock movements, and reverses proportional loyalty points.
Void entire sale: Available on untouched completed sales — reverses the full sale, restores all stock, logs void stock movements, and reverses loyalty points.
Printable receipt (/sale/{id}/receipt): Clean 80mm thermal-printer-friendly receipt showing store header, receipt #, date, cashier, customer (if attached), status (if refunded/voided), itemized prices/tax, totals, payment/change details, and a Print Receipt button.
6. Customers (/customer)

Track repeat buyers:

Create, view, edit, and delete customers (name, optional unique email, phone, and loyalty points).
Search customers by name, email, or phone.
Customer detail page: Shows loyalty points balance and full Purchase History with links to each sale and receipt.
Customers with purchase history cannot be deleted.
7. Users (/user)

Manage staff/cashier names and roles:

Create, view, edit, and delete staff members shown in the cashier/staff dropdowns.
Staff members assigned to existing sales cannot be deleted.

What's Not Built Yet (for context)
No login/accounts/permissions: Staff select their name from a dropdown; anyone can access all pages (we've deferred authentication).
No dashboard or reports: No daily revenue summary, top-selling products, date-range sales filtering, or CSV export yet (Phase 3).
No cash drawer / shift tracking: No opening float, closing cash count, or expected-vs-actual variance per shift yet (Phase 3).
Full-page refreshes on cart actions: Clicking Add / Set / Filter reloads the page instead of updating just the cart panel in place (Phase 4).
