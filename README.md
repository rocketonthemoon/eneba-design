# Untitled

Design files saved by weft. Every checkpoint is a commit, and this folder is kept up to date with the latest one; see the commit history for when each was saved.

## Screens

Open any screen's HTML file in a browser to see it.

### Marketplace (Desktop & Mobile)

| Screen | Size | File |
| --- | --- | --- |
| Eneba Homepage — Desktop (1440px) | 1440px × fit-content | [marketplace-desktop-mobile/eneba-homepage-desktop-1440px.html](marketplace-desktop-mobile/eneba-homepage-desktop-1440px.html) |
| Eneba Homepage — Mobile (390px) | 390px × fit-content | [marketplace-desktop-mobile/eneba-homepage-mobile-390px.html](marketplace-desktop-mobile/eneba-homepage-mobile-390px.html) |

### Design System & States

| Screen | Size | File |
| --- | --- | --- |
| Eneba Design System & Component States | 1440px × fit-content | [design-system-states/eneba-design-system-component-states.html](design-system-states/eneba-design-system-component-states.html) |

### Product Detail

| Screen | Size | File |
| --- | --- | --- |
| Product Detail — Desktop (1440px) | 1440px × fit-content | [product-detail/product-detail-desktop-1440px.html](product-detail/product-detail-desktop-1440px.html) |
| Product Detail — Mobile (390px) | 390px × fit-content | [product-detail/product-detail-mobile-390px.html](product-detail/product-detail-mobile-390px.html) |

### Cart & Checkout

| Screen | Size | File |
| --- | --- | --- |
| Cart — Step 1 (1440px) | 1440px × fit-content | [cart-checkout/cart-step-1-1440px.html](cart-checkout/cart-step-1-1440px.html) |
| Checkout Payment — Step 2 (1440px) | 1440px × fit-content | [cart-checkout/checkout-payment-step-2-1440px.html](cart-checkout/checkout-payment-step-2-1440px.html) |
| Cart — Mobile (390px) | 390px × fit-content | [cart-checkout/cart-mobile-390px.html](cart-checkout/cart-mobile-390px.html) |
| Checkout Payment — Mobile (390px) | 390px × fit-content | [cart-checkout/checkout-payment-mobile-390px.html](cart-checkout/checkout-payment-mobile-390px.html) |

## What's in here

- **One folder per page**, with an HTML file per screen.
- **`tokens.css`**: colours, fonts and other variables. **`components.css`**: the shared classes. **`tokens.json`**: the same tokens as JSON.
- **`icons.svg`**: every icon, as one SVG sprite.
- **`assets/`** and **`fonts/`**: the images and uploaded fonts the screens use, when there are any.
- **`.weft/`**: the editable design data weft reads back when you pull (`project.json` and one file per layer). Edit the design in weft, not these files: the HTML and CSS here are regenerated at every checkpoint.
