THE SWEET SPOT - SECURE STATIC ORDERING WEBSITE

SETUP BEFORE PUBLISHING
1. Open index.html in a text editor.
2. Find: const SHOP_WHATSAPP = "91XXXXXXXXXX";
3. Replace it with the shop WhatsApp number including India country code 91.
   Example format: 919876543210 (digits only).
4. Edit product names and sample prices in the products array.
5. Test on your phone before sharing the link.

PUBLISHING
- Upload the contents of this folder to Netlify or Vercel as a static site.
- _headers applies security headers on Netlify.
- vercel.json applies security headers on Vercel.
- Use HTTPS and enable two-factor authentication on your hosting account.

SECURITY NOTES
- No customer database, passwords, admin login, payment processing, cookies,
  analytics, third-party scripts or external image dependencies are used.
- Customer information is placed into a WhatsApp message only after the
  customer taps the button. The customer reviews and sends the message.
- This reduces the attack surface, but no website can be guaranteed
  100% unhackable. Protect the hosting account and domain account.
- Do not add an admin panel or collect card/UPI PIN/password details to this
  static site. If online payments or stored customer accounts are needed,
  use a reputable payment provider and a properly secured backend.
