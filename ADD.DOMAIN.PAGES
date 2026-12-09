# Configure a Custom Domain for GitHub Pages

This guide explains how to connect a root domain (`yourdomain.com`) and a www subdomain (`www.yourdomain.com`) to GitHub Pages using GoDaddy DNS records.

Before proceeding, make sure your website is successfully deployed and accessible through the default GitHub Pages URL.

## 1. Add a Custom Domain to GitHub Pages

1. Open your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Custom domain**, enter `yourdomain.com`.
4. Click **Save**.
5. Configure the DNS records in GoDaddy as described below.

## 2. Configure DNS Records in GoDaddy

1. Log in to GoDaddy.
2. Open **My Products → Domains → yourdomain.com → Manage DNS**.
3. Check the existing DNS records:

   - If there is an A record with the name `@` and the value `Parked`, delete it or replace it with the first GitHub Pages IP address.
   - Remove any conflicting A or AAAA records for the root domain that point to another hosting provider.
   - If domain forwarding is enabled for the root domain, disable it.
   - Do not delete other DNS records, such as NS, SOA, email-related records, or records for other subdomains.

### Configure the Root Domain

Add or update the following four A records:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | @ | 185.199.108.153 | 1 hour |
| A | @ | 185.199.109.153 | 1 hour |
| A | @ | 185.199.110.153 | 1 hour |
| A | @ | 185.199.111.153 | 1 hour |

These A records connect the root domain (`yourdomain.com`) to GitHub Pages.

### Configure the www Subdomain

Add or update the following CNAME record:

| Type | Name | Value | TTL |
|---|---|---|---|
| CNAME | www | username.github.io | 1 hour |

Replace `username` with your GitHub username or organization name.

Do not include `https://` or the repository name in the CNAME value.

This CNAME record connects `www.yourdomain.com` to GitHub Pages.

When both the root domain and the www subdomain are configured correctly, GitHub Pages automatically redirects the www subdomain to the root domain if the root domain is configured as the custom domain.

## 3. Verify the Domain and Enable HTTPS

1. Return to your GitHub repository.
2. Go to **Settings → Pages**.
3. Check the DNS verification status.
4. Wait until GitHub displays **DNS check successful**.
5. Wait for GitHub to finish setting up the HTTPS certificate.
6. Enable **Enforce HTTPS** when the option becomes available.

DNS verification and HTTPS certificate provisioning may take time. If **Enforce HTTPS** is unavailable, wait and check again later.

## 4. Test the Website

Test the website using both URLs:

- `https://yourdomain.com`
- `https://www.yourdomain.com`

Test the website in Chrome, Firefox, and Microsoft Edge to confirm that it is accessible over HTTPS.

## Important Notes

- A newly purchased domain may already contain default DNS records from GoDaddy.
- Leaving a default `Parked` A record when configuring a root domain may cause DNS conflicts and HTTPS certificate provisioning issues.
- The root domain and www subdomain can be configured at the same time.
- Even after DNS verification is complete, GitHub Pages may need additional time to set up the HTTPS certificate.
- GitHub Pages automatically provides and renews HTTPS certificates. You do not need to purchase or manually configure an SSL certificate.
- Enable **Enforce HTTPS** once the HTTPS certificate is ready.
- After configuring a custom domain, the original GitHub Pages website URL will redirect to the custom domain.
- If you are using Firebase Authentication, add your custom domain to the authorized domains list under **Firebase Console → Authentication → Settings → Authorized domains**.

