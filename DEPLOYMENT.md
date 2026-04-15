# Cloudflare Pages Deployment Guide

## Prerequisites

1. A Cloudflare account (sign up at https://dash.cloudflare.com/sign-up)
2. A Resend account with API key (sign up at https://resend.com)
3. Node.js installed on your machine

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Resend API

1. Get your Resend API key from https://resend.com/api-keys
2. Verify your domain in Resend (or use the test domain for development)
3. Update the email addresses in `functions/api/contact.js`:
   - Change `from` field to your verified domain email
   - Change `to` field to your law firm's email address

### 3. Deploy to Cloudflare Pages

#### Option A: Deploy via Cloudflare Dashboard (Recommended)

1. Go to https://dash.cloudflare.com
2. Navigate to **Workers & Pages** → **Create application** → **Pages**
3. Connect your Git repository (GitHub, GitLab, etc.)
4. Configure build settings:
   - **Build command:** Leave empty (static site)
   - **Build output directory:** `/` (root directory)
5. Click **Save and Deploy**

#### Option B: Deploy via Wrangler CLI

```bash
# Login to Cloudflare
npx wrangler login

# Deploy the site
npx wrangler pages deploy . --project-name=hlapl-site
```

### 4. Add Environment Variables

After deployment, add your Resend API key as a secret:

1. Go to your Pages project in Cloudflare Dashboard
2. Navigate to **Settings** → **Environment variables**
3. Add a new variable:
   - **Variable name:** `RESEND_API_KEY`
   - **Value:** Your Resend API key
   - **Environment:** Production (and Preview if needed)
4. Click **Save**

Or via CLI:

```bash
npx wrangler pages secret put RESEND_API_KEY --project-name=hlapl-site
```

### 5. Update Your HTML Forms

Update your contact forms to submit to the Cloudflare Function:

```html
<form action="/api/contact" method="POST">
  <input type="text" name="name" required placeholder="Your Name">
  <input type="email" name="email" required placeholder="Your Email">
  <input type="tel" name="phone" placeholder="Phone Number">
  <input type="text" name="subject" placeholder="Subject">
  <textarea name="message" required placeholder="Your Message"></textarea>
  <button type="submit">Send Message</button>
</form>
```

Or use JavaScript for AJAX submission:

```javascript
document.querySelector('form').addEventListener('submit', async (e) => {
  e.preventDefault();
  
  const formData = new FormData(e.target);
  
  try {
    const response = await fetch('/api/contact', {
      method: 'POST',
      body: formData
    });
    
    const result = await response.json();
    
    if (result.success) {
      alert('Message sent successfully!');
      e.target.reset();
    } else {
      alert('Error: ' + result.error);
    }
  } catch (error) {
    alert('Failed to send message. Please try again.');
  }
});
```

### 6. Custom Domain (Optional)

1. In Cloudflare Dashboard, go to your Pages project
2. Navigate to **Custom domains**
3. Click **Set up a custom domain**
4. Enter your domain name
5. Follow the DNS configuration instructions

## Testing Locally

Test your site locally before deploying:

```bash
npm run dev
```

This will start a local development server with the Cloudflare Pages Functions.

## Important Notes

- The contact form handler is at `/api/contact`
- CORS is enabled for all origins (adjust in `contact.js` if needed)
- Form submissions are validated server-side
- Emails are sent via Resend API
- Make sure to update the email addresses in `functions/api/contact.js`

## Troubleshooting

### Form submissions not working
- Check that `RESEND_API_KEY` is set in environment variables
- Verify your domain is verified in Resend
- Check the Cloudflare Pages Functions logs

### Emails not being received
- Verify the `to` email address in `contact.js`
- Check your Resend dashboard for delivery status
- Ensure your Resend API key has the correct permissions

## Support

For issues with:
- Cloudflare Pages: https://developers.cloudflare.com/pages/
- Resend API: https://resend.com/docs
