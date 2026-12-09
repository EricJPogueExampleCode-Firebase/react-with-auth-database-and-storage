# Configure a Custom Domain for Firebase Hosting

## 1. Add a Subdomain to Firebase Hosting

Example: `firebase.yourdomain.com`

1. Open the [Firebase Console](https://console.firebase.google.com/) and go to **Hosting**.
2. Click **Add custom domain**.
3. Enter `firebase.yourdomain.com` and continue.
4. If Firebase asks whether to redirect the domain to an existing website, do not choose redirect. Set up the domain to use Firebase Hosting directly.
5. Firebase provides DNS records to add in GoDaddy.
6. Open **GoDaddy → My Products → Domains → yourdomain.com → Manage DNS**, and add the DNS records Firebase gives you:

   | Type | Name | Value | TTL |
   |---|---|---|---|
   | CNAME | firebase | yourapp.web.app | 1 hour |

   Use the exact DNS records provided by Firebase.

7. Return to Firebase Hosting and check the domain status. DNS verification may take time.
8. Wait for Firebase to finish setting up the subdomain and its HTTPS certificate. The status should show **Connected**.
9. Test the website at `https://firebase.yourdomain.com`.

**Note:** When setting up only a subdomain, you may not need to modify the existing root domain's DNS records.

## 2. Add a Root Domain to Firebase Hosting

Example: `yourdomain.com`

1. Open the [Firebase Console](https://console.firebase.google.com/) and go to **Hosting**.
2. Click **Add custom domain**.
3. Enter `yourdomain.com` and continue.
4. If Firebase asks whether to redirect the domain to an existing website, do not choose redirect. Set up the domain to use Firebase Hosting directly.
5. Firebase provides DNS records to add in GoDaddy.
6. Open **GoDaddy → My Products → Domains → yourdomain.com → Manage DNS**.
7. Check the existing DNS records before adding the Firebase records:

   - If there is an A record with the name `@` and the value `Parked`, delete it.
   - Remove any conflicting A or AAAA records for the root domain that point to another hosting provider.
   - If domain forwarding is enabled for the root domain, disable it.
   - Keep other DNS records, including records for other subdomains and email services.

8. Add the DNS records Firebase gives you:

   | Type | Name | Value | TTL |
   |---|---|---|---|
   | A | @ | IP address provided by Firebase | 1 hour |
   | TXT (if required) | @ | Verification value provided by Firebase | 1 hour |

   Use the exact DNS records provided by Firebase.

9. Return to Firebase Hosting and check the domain status. DNS verification may take time.
10. Wait for Firebase to finish setting up the root domain and its HTTPS certificate. The status should show **Connected**.
11. Test the website at `https://yourdomain.com`.

## Important Notes

- You can configure a root domain and a subdomain at the same time. You do not need to wait for one to finish before adding the other.
- A newly purchased domain may already contain default DNS records from GoDaddy.
- Leaving a default `Parked` A record when configuring a root domain may cause DNS conflicts and HTTPS certificate provisioning issues.
