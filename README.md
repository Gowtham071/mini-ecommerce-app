# Mini E-Commerce App with Interactive Cart

A responsive product catalogue and interactive shopping cart web application built with HTML5, CSS3, and Vanilla JavaScript for the **InternCircle Internship** project.

## Features Implemented
- **Product Catalogue (`products`):** Displays electronics and developer gear with category filtering (`All`, `Hardware`, `Accessories`, `Audio`) and `data-product-id` attributes.
- **Cart State Management:** Manages quantities keyed by product ID via `addToCart(id)`, `changeQuantity(id, delta)`, and `removeItem(id)`.
- **Dynamic INR Totals (`reduce`):** Computes subtotals with `Array.prototype.reduce`, applies a free-delivery threshold (>= ₹1,500) and a 10% bulk discount (>= ₹3,000), and formats currency using `toLocaleString('en-IN', { style: 'currency', currency: 'INR' })`.
- **Interactive Cart Table:** Renders line items, quantity increment/decrement buttons, item removal, and an empty-cart message.
- **Checkout Preview Modal (`<dialog>`):** Opens an accessible native `<dialog>` summarizing the order, clearly labeled as a demonstration with no payment processed.
- **Persistence (`localStorage`):** Saves and restores cart state across browser reloads.

## Project Structure
```text
mini-ecommerce-app/
├── index.html   # Store layout, product grid, cart panel & checkout <dialog>
├── style.css    # Responsive two-column store layout, table & modal styling
├── app.js       # Product array, cart logic, INR formatting & localStorage
└── README.md    # Project documentation
```
