# Krishna Studio Website

A single-file, zero-dependency website (`index.html`) paired with Hostinger Apache security configuration (`.htaccess`).

## Deployment to Hostinger

1. Edit `index.html` using the configuration steps below.
2. Upload `index.html` and `.htaccess` into your Hostinger `public_html/` folder.
3. Ensure SSL is enabled in Hostinger hPanel so HTTPS redirects and HSTS work cleanly.

---

## Where to customise your details in `index.html`

Search for the `SITE_CONFIG` block inside the `<script>` tag near the bottom of `index.html`, plus the head metadata tags:

### 1. Payment links (`SITE_CONFIG.paymentLinks`)
Paste your hosted checkout URLs for each package:
- **`inr`**: Razorpay Payment Links (supports UPI, cards, netbanking, and wallets).
- **`usd`**: Stripe Payment Links or PayPal.me / PayPal hosted links.

```js
paymentLinks: {
  starter: {
    inr: 'https://rzp.io/l/krishna-starter-inr',
    usd: 'https://buy.stripe.com/krishna-starter-usd'
  },
  growth: {
    inr: 'https://rzp.io/l/krishna-growth-inr',
    usd: 'https://buy.stripe.com/krishna-growth-usd'
  },
  business: {
    inr: 'https://rzp.io/l/krishna-business-inr',
    usd: 'https://buy.stripe.com/krishna-business-usd'
  },
  premium: {
    inr: 'https://rzp.io/l/krishna-premium-inr',
    usd: 'https://buy.stripe.com/krishna-premium-usd'
  }
}
```

### 2. WhatsApp number (`SITE_CONFIG.whatsappNumber`)
Enter your WhatsApp business number in international format **without** `+`, spaces, or dashes (e.g., `919876543210` for India):

```js
whatsappNumber: '919876543210'
```

### 3. Contact email
Update `hello@krishnstudio.com` in:
- The footer contact link (`mailto:hello@krishnstudio.com`)
- The legal dialog (Terms, Privacy, Refund notices)
- The JSON-LD `ProfessionalService` block in `<head>`

### 4. Domain name
Replace `https://krishnstudio.com/` in:
- `<link rel="canonical" href="https://krishnstudio.com/" />`
- `<meta property="og:url" content="https://krishnstudio.com/" />`
- The JSON-LD `ProfessionalService` `url` field in `<head>`

### 5. Real client testimonials
Locate the `<!-- TESTIMONIALS_PLACEHOLDER -->` section above the comparison block in `index.html` when you are ready to insert verified client quotes, names, and businesses.
