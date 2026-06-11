# Zipify OCU Slide Cart Drawer Public API

Welcome to the Zipify OneClickUpsell (OCU) Slide Cart Drawer Public API. This documentation will walk you through the base events you can use to control the OCU Slide Cart Drawer and react to its lifecycle on your store.

The Cart Drawer API is event-driven. You control the drawer by dispatching standard DOM events on `window`, and you react to its state changes by listening to events with the `ocu:` prefix. No additional initialization code is required: the events become available as soon as the Cart Drawer is loaded on the page.

All customizations should run after the Cart Drawer is ready. Use the `ocu:cart:loaded` event as the entry point:

```javascript
addEventListener('ocu:cart:loaded', () => {
    // The Cart Drawer is ready, place your customizations here
});
```

To place your code on the storefront, follow the [Using Liquid for Customizations](https://github.com/ZipifyApps/ocu/wiki/Public-API#using-liquid-for-customizations) section of the Public API guide.

> **Note:** if you are looking for the pre-purchase popup customization fields, see the [Public API](https://github.com/ZipifyApps/ocu/wiki/Public-API) page.

## Base Events

### Cart loaded

| Event             | Description                                                                                                                                                                          |
|:------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ocu:cart:loaded` | Fired once the Cart Drawer is fully loaded and ready to use. Use it as the entry point for all customizations: any of the events below can be safely dispatched after it has fired. |

**Example:**
```javascript
addEventListener('ocu:cart:loaded', () => {
    console.log('cart drawer ready');
});
```

&nbsp;

### Open cart

| Event           | Description                                                                                              |
|:----------------|:-----------------------------------------------------------------------------------------------------------|
| `ocu:cart:open` | Dispatch this event to open the Cart Drawer. The cart contents are refreshed automatically before rendering. |

**Example:**
```javascript
dispatchEvent(new Event('ocu:cart:open'));
```

&nbsp;

### Open updated cart

| Event                   | Description                                                                                                                                                                                                       |
|:------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ocu:cart:open:updated` | Dispatch this event to re-fetch the cart first and open the Cart Drawer once the update completes. Useful when your code has just modified the cart through the Shopify AJAX API and the drawer must show the latest state. |

**Example:**
```javascript
dispatchEvent(new Event('ocu:cart:open:updated'));
```

&nbsp;

### Update cart

| Event             | Description                                                                                                                  |
|:------------------|:--------------------------------------------------------------------------------------------------------------------------------|
| `ocu:cart:update` | Dispatch this event to re-fetch the cart and re-render the Cart Drawer contents and the cart counter without opening the drawer. |

**Example:**
```javascript
dispatchEvent(new Event('ocu:cart:update'));
```

&nbsp;

### Cart updated

| Event              | Description                                                                                                                         |
|:-------------------|:-----------------------------------------------------------------------------------------------------------------------------------|
| `ocu:cart:updated` | Fired when the cart has been re-fetched and the Cart Drawer has been re-rendered. Listen to it to run code after the cart refreshes. |

**Example:**
```javascript
addEventListener('ocu:cart:updated', () => {
    console.log('cart drawer refreshed');
});
```

&nbsp;

### Cart changing

| Event               | Description                                                                                            |
|:--------------------|:--------------------------------------------------------------------------------------------------------|
| `ocu:cart:changing` | Fired when a cart change starts, for example when a customer clicks an "Add to cart" button on the page. |

**Example:**
```javascript
addEventListener('ocu:cart:changing', () => {
    console.log('cart is about to change');
});
```

&nbsp;

### Product added

| Event               | Description                                                                                                         |
|:--------------------|:-----------------------------------------------------------------------------------------------------------------------|
| `ocu:product:added` | Fired when a product has been added to the cart. The added line item is available in the `event.detail.item` property. |

**Example:**
```javascript
addEventListener('ocu:product:added', ({ detail: { item } }) => {
    console.log(item);
});
```

&nbsp;

### Subscribe to cart changes

The Cart Drawer does not have a single "cart changed" event, but you can pair the events above to execute your callback after any cart change:

```javascript
const exampleCallback = () => console.log('OCU cart changed');

class SubscribeCartChange {
    callback;
    events = {
        'ocu:cart:changing': 'ocu:product:added',
        'ocu:cart:update': 'ocu:cart:updated',
    };
    constructor(callback) {
        this.callback = callback;
        this.subscribe();
    }
    listen(event) {
        addEventListener(event, this.callback, { once: true });
    }
    subscribe() {
        Object.entries(this.events).forEach(([start, end]) => {
            addEventListener(start, () => this.listen(end));
        });
    }
}

new SubscribeCartChange(exampleCallback);
```

If you also need to know exactly what changed, use the extended variant below. It compares the current cart state (available at `Zipify.Cart.cart`) with the previous one after every change and passes the `added`, `removed`, and `quantityChanged` line items to your callback:

```javascript
// Subscribe to common cart changes
class SubscribeCartChange {
    callback;
    lastCart;
    events = {
        'ocu:cart:changing': 'ocu:product:added',
        'ocu:cart:update': 'ocu:cart:updated',
    };
    constructor(callback) {
        this.callback = callback;
        this.cartChanged = this.cartChanged.bind(this)
        this.subscribe();
    }
    listen(event) {
        addEventListener(event, this.cartChanged, { once: true });
    }
    cartChanged() {
        const cart = Zipify.Cart.cart;
        const currentIds = cart.items.map(item => item.id);
        const removed = this.lastCart.items.filter(item => !currentIds.includes(item.id));

        const added = [];
        const quantityChanged = [];

        for (const item of cart.items) {
          const lastItem = this.lastCart.items.find(last => last.id === item.id);

          if (!lastItem) {
            added.push(item);
            continue;
          }

          if (Number(item.quantity) !== Number(lastItem.quantity)) {
            quantityChanged.push(item);
          }
        }

        this.lastCart = this.clone(Zipify.Cart.cart);

        if (added.length || removed.length || quantityChanged.length) {
          this.callback({
            added,
            removed,
            quantityChanged
          });
        }
    }
    subscribe() {
        addEventListener('ocu:cart:loaded', () => {
            this.lastCart = this.clone(Zipify.Cart.cart);
        });

        Object.entries(this.events).forEach(([start, end]) => {
            addEventListener(start, () => this.listen(end));
        });
    }
    clone(obj) {
      return JSON.parse(JSON.stringify(obj));
    }
}

new SubscribeCartChange(({ added, removed, quantityChanged }) => {
  console.log({ added, removed, quantityChanged });
})
```

&nbsp;

## Open Cart Drawer

To open the Cart Drawer from your own code, dispatch the `ocu:cart:open` event:

```javascript
dispatchEvent(new Event('ocu:cart:open'));
```

For example, to open the drawer from a custom element on the page:

```javascript
document.querySelector('.custom-cart-icon')?.addEventListener('click', (event) => {
    event.preventDefault();
    dispatchEvent(new Event('ocu:cart:open'));
});
```

> **Note:** to make sure the drawer shows the latest cart state after your code has modified the cart, dispatch `ocu:cart:open:updated` instead.

&nbsp;

## Disable Cart Drawer

To completely disable the Cart Drawer on a page, dispatch the `ocu:runtime:error` event once the drawer has loaded:

```javascript
addEventListener('ocu:cart:loaded', () => dispatchEvent(new Event('ocu:runtime:error')));
```

If the OCU Pre-Purchase offers are also enabled on the store, add the following code as well:

```javascript
if (Zipify.OCU) Zipify.OCU.api.callbackBeforeRedirect = async () => ({});
```

> **Note:** you can combine this with Liquid control flow to disable the drawer only on specific templates or pages, see [Other opportunities](https://github.com/ZipifyApps/ocu/wiki/Public-API#other-opportunities).
