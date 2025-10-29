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

```javascript
{% assign api = shop.metafields.zipifyoneclickupsell | size %}{%- unless api == 0 -%}
<script>

addEventListener('ocu:cart:loaded', () => { const CONFIG = {
    
    threshold: 7500,                              // Cart threshold in cents
    giftItems: [47850318627109, 47850318758181],  // Shopify variant IDs
    hide: {
        quantity: true,                           // Hide quantity selector
        price: false,                             // Hide price
        removeButton: true                        // Hide remove button
    }

};class OCUGiftManager{constructor(t){this.target=t.threshold,this.giftItems=t.giftItems,this.giftItemsString=this.giftItems.toString(),this.updateDelay=500,this.hide={quantity:t.hide?.quantity??!0,price:t.hide?.price??!1,removeButton:t.hide?.removeButton??!1,get priceQuantity(){return this.price&&this.quantity}},this.processing=!1,this.properties=JSON.stringify({gift:this.giftItemsString}),this.observer=null,this.init()}init(){new this.SubscribeCartChange(t=>this.addGift(t)),addEventListener("ocu:cart:updated",()=>{this.hideControls(),this.startObserver()})}startObserver(){this.stopObserver();let t=document.querySelector(".ocu-cart-drawer");t&&(this.observer=new MutationObserver(()=>{this.hideControls()}),this.observer.observe(t,{childList:!0,subtree:!0,attributes:!0,attributeFilter:["data-properties"]}),setTimeout(()=>this.stopObserver(),2e3))}stopObserver(){this.observer&&(this.observer.disconnect(),this.observer=null)}giftKeys(){return Zipify.Cart.cart.items.reduce((t,e)=>e.properties?.gift!==this.giftItemsString?t:[...t,e.key],[])}hideControls(){let t=document.querySelectorAll(".ocu-cart-drawer [data-properties]"),e=[...t].filter(t=>t.dataset.properties===this.properties).map(t=>t.querySelector(".ocu-cart-line-item"));e.forEach(t=>{let e=t.closest("[data-key]")?.dataset.key,i=Zipify.Cart.cart.items.find(t=>t.key===e)?.final_line_price===0,r=t.querySelector(".ocu-cart-line-price-quantity"),s=r?.querySelector(".ocu-quantity"),a=r?.querySelector(".ocu-cart-line-price"),c=t.querySelector(".ocu-cart-line-item-product-property"),o=t.querySelector(".ocu-cart-line-item-remove");c?.remove(),this.hide.removeButton&&i&&o?.remove(),r&&(this.hide.priceQuantity?r.innerHTML="":(this.hide.price&&(a.style.visibility="hidden"),this.hide.quantity&&(s.style.visibility="hidden")))})}async request(t,e,i){dispatchEvent(new CustomEvent("ocu:cart:changing",{detail:{gift:!0}}));let{error:r}=await Zipify.Cart.http.request(`/cart/${t}.js`,{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify(e)});if(r)return console.log("ocu gift error: ",r.message);if(0===i)return;let s=()=>dispatchEvent(new CustomEvent("ocu:cart:update",{detail:{gift:!0,appropriate:!1}}));setTimeout(s),setTimeout(s,1e3)}removeItems(){let t=(t,e)=>e.length>1&&e.length-1===t?t:0;this.giftKeys().forEach((e,i,r)=>this.request("change",{id:e,quantity:0},t(i,r)))}async addItems(){if(this.giftKeys().length||this.processing)return;this.processing=!0;let t=this.giftItems.map(t=>({id:t,properties:{gift:this.giftItemsString}}));await this.request("add",{items:t}),this.processing=!1}handleCartUpdate(){setTimeout(()=>{if(Zipify.Cart.cart.total_price<this.target)return this.removeItems();this.addItems()},this.updateDelay)}addGift(t){if(!t.detail?.gift){if("ocu:product:added"!==t.type)return this.handleCartUpdate();addEventListener("ocu:cart:updated",()=>this.handleCartUpdate(),{once:!0})}}SubscribeCartChange=class{callback;events={"ocu:cart:changing":"ocu:product:added","ocu:cart:update":"ocu:cart:updated"};constructor(t){this.callback=t,this.subscribe()}listen(t,e){addEventListener(t,()=>this.callback(e),{once:!0})}subscribe(){Object.entries(this.events).forEach(([t,e])=>{addEventListener(t,t=>this.listen(e,t))})}}} new OCUGiftManager(CONFIG);});
</script>
{%- endunless -%}
```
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

