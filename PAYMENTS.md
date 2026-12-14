# Razorpay payments (Pricing page)

The Pricing page (`src/pricing/index.html`, served at `/pricing/`) opens Razorpay Checkout
when a paid plan is chosen. To switch it on:

1. In the Razorpay Dashboard copy your **Key Id** (test keys start with `rzp_test_`, live with `rzp_live_`).
2. Open `src/pricing/index.html` and set `RAZORPAY_KEY_ID` in the `VARKYRO_PAY` block. Edit plan names and prices in `PLANS` (prices are in rupees).
3. Never put the **Key Secret** in the page. It belongs only on your server.

## Recommended: create the order and verify the payment on a server

Without a server the page still opens Checkout, but you cannot be sure a payment is real. Add two endpoints
and put their URLs in `ORDER_ENDPOINT` and `VERIFY_ENDPOINT`.

```js
// server.js  (Node 18+, npm i express razorpay)
const express = require('express');
const Razorpay = require('razorpay');
const crypto = require('crypto');
const app = express();
app.use(express.json());
const rz = new Razorpay({ key_id: process.env.RZP_KEY_ID, key_secret: process.env.RZP_KEY_SECRET });

app.post('/create-order', async (req, res) => {
  const { amount, currency } = req.body;           // amount in paise
  const order = await rz.orders.create({ amount, currency, receipt: 'rcpt_' + Date.now() });
  res.json({ order_id: order.id });
});

app.post('/verify', (req, res) => {
  const { razorpay_order_id, razorpay_payment_id, razorpay_signature } = req.body;
  const expected = crypto.createHmac('sha256', process.env.RZP_KEY_SECRET)
    .update(razorpay_order_id + '|' + razorpay_payment_id).digest('hex');
  res.json({ ok: expected === razorpay_signature });   // grant the plan only when ok is true
});

app.listen(3000);
```

Allow your site's origin with CORS on those two routes. Then grant the paid plan in your own
database only after `/verify` returns `ok: true`.

Note: these payments do not unlock Puter's own plan features. They record that your customer paid you;
what a paid plan unlocks in your product must be done by your server.
