# 📦 OCU Gift Manager Installation Guide

## Overview
Automatically add/remove gift items based on cart threshold using OCU (One Click Upsell).

---

## Installation Steps

### 1️⃣ Create snippet file

**File location:** `snippets/ocu-gift.liquid`

1. Go to Shopify Admin → Online Store → Themes
2. Click "Edit code"
3. In the left sidebar, find "Snippets" section
4. Click "Add a new snippet"
5. Name it: `ocu-gift`
6. Paste the OCU Gift Manager code (provided separately)
7. Click "Save"

---

### 2️⃣ Include in theme layout

**File location:** `layout/theme.liquid`

1. Open `theme.liquid` file
2. Find the closing `</body>` tag (near the end of file)
3. Add this line **before** `</body>`:

```liquid
{% render 'ocu-gift' %}
```

4. Click "Save"

---

## Configuration

### Configuration Options

Edit the configuration section in `ocu-gift.liquid`:

```javascript
threshold: 7500,  // Cart value threshold (in cents)
giftItems: [
    47850318627109,  // First gift variant ID
    47850318758181   // Second gift variant ID
],
hide: {
    quantity: true,       // Hide quantity selector for gifts
    price: false,         // Hide price for gifts
    removeButton: false   // Hide remove button for gifts
}
```

#### Parameters explained:

**`threshold`** (number)
- Cart total in cents (e.g., 7500 = $75.00)
- Gifts are added when cart total ≥ threshold
- Gifts are removed when cart total < threshold

**`giftItems`** (array of numbers)
- List of Shopify variant IDs to add as gifts
- Can have multiple gift items
- All items in array will be added together

**`hide.quantity`** (boolean)
- `true` = Hide quantity selector for gift items
- `false` = Show quantity selector (customer can modify)

**`hide.price`** (boolean)
- `true` = Hide price for gift items
- `false` = Show price

**`hide.removeButton`** (boolean)
- `true` = Hide remove button (customer cannot remove)
- `false` = Show remove button

---

## Creating Buy X Get Y Discount

To make gifts free when threshold is reached, create a Shopify discount:

### Steps:

1. **Go to Shopify Admin**
   - Navigate to: Discounts → Create discount

2. **Select "Buy X Get Y"**
   - Click "Buy X Get Y" discount type

3. **Configure "Customer buys"**
   - Minimum purchase amount: Set to your threshold (e.g., $75.00)
   - Any items from: All products (or specific collections)

4. **Configure "Customer gets"**
   - Quantity: 1 (or number of gift items)
   - Any items from: Specific products
   - Select your gift product(s)
   - At a discounted value: 100% (free)

5. **Combinations**
   - Allow discount to combine with other discounts (optional)
---

## Examples

### Example 1: Free gift at $100
```javascript
threshold: 10000,  // $100.00
giftItems: [12345678901234],
hide: {
    quantity: true,
    price: true,
    removeButton: true
}
```

### Example 2: Multiple gifts at $50
```javascript
threshold: 5000,  // $50.00
giftItems: [12345678901234, 98765432109876],
hide: {
    quantity: true,
    price: false,
    removeButton: false
}
```

### Example 3: Visible gift with controls
```javascript
threshold: 7500,  // $75.00
giftItems: [12345678901234],
hide: {
    quantity: false,  // Customer can change quantity
    price: false,     // Price is visible
    removeButton: false  // Customer can remove
}
```

---

## Testing

1. Add products to cart until total is **below** threshold
   - Verify gifts are NOT in cart

2. Add more products to reach threshold
   - Verify gifts are automatically added

3. Remove products to go below threshold
   - Verify gifts are automatically removed

4. Check that hidden controls are properly hidden

