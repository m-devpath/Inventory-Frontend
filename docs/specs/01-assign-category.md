# Unit 1: Assign a category to a product

## Goal
The owner can choose a category when adding or editing a product.

## Behavior
- The Add form and the Edit mode on /products show a category dropdown.
- The dropdown lists the logged-in user's categories, plus "No category".
- Default is "No category".
- Each product in the list shows its category name, or "Uncategorized".

## Backend changes (Inventory-API)
- updateProduct: accept optional `category_id`. A number assigns it,
  `null` removes it, missing leaves it unchanged.
- Assigning another user's category must be rejected.

## Must not break
- Existing create, edit, delete for products and categories
- Ownership checks and current validation (name, price, quantity)

## How I will check it
1. Add a product with a category: it shows the category name.
2. Add a product with "No category": it shows "Uncategorized".
3. Edit a product's category, refresh: the change stays.
4. Set a product back to "No category", refresh: it stays uncategorized.
5. Send another user's category_id with httpie: rejected.

## Out of scope
Filtering, empty-state guidance, and safe delete (Units 2-4).
