# ✉️ Sending Your App's Emails with Resend

![Resend](https://img.shields.io/badge/Email-Resend-000000)
![Firebase](https://img.shields.io/badge/Built%20on-Firebase-FFCA28?logo=firebase&logoColor=black)
![DNS: Cloudflare](https://img.shields.io/badge/DNS-Cloudflare-F38020?logo=cloudflare&logoColor=white)
![TypeScript](https://img.shields.io/badge/Code-TypeScript-3178C6?logo=typescript&logoColor=white)
[![Last updated](https://img.shields.io/github/last-commit/ImmuneMoon/Sending-App-Email-with-Resend?label=updated)](https://github.com/ImmuneMoon/Sending-App-Email-with-Resend/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey)](LICENSE)

**📄 [Download the PDF](Sending-App-Email-with-Resend.pdf)**

## 📖 Overview
**Sending Your App's Emails with Resend** sets up the service emails an app has to send, such as notices before an account changes or reminders, using **Resend** and your own domain. It follows a real setup for a small app on Firebase, with its domain's DNS at Cloudflare.

It covers adding your domain and its DNS records, verification, adding DMARC by hand, sharing one free quota between two sites, a sending-only key, and a small server function that sends each queued email through Resend's API without ever sending one twice. Then it covers sending your first test email.

## ⚠️ Important Notes
* **Firebase Extensions shut down on March 31, 2027,** according to the Extensions Hub. That includes the "Trigger Email from Firestore" extension many guides use, so this guide sends through Resend's API from a function of your own instead (**Section 9**).
* **The free plan's quota is per account, not per domain:** 100 emails a day and 3,000 a month. Sites that share an account share it (**Section 7**).
* **Never paste an API key into a chat, email, or screenshot.** Type it only into your own terminal or your host's secret settings.
* **This isn't legal advice.** If your Terms promise notices by email, check the wording, and the notice periods, with a qualified professional.

## 🚀 How to Use
Download the PDF above, or read on below. Work through the sections in order. Most steps happen in Resend's and Cloudflare's dashboards; **Sections 8 and 9** use a terminal.

This guide works alongside these:
* [Connecting a Custom Domain to Firebase App Hosting](https://github.com/ImmuneMoon/Connecting-a-Custom-Domain-to-Firebase-App-Hosting) - Moving your domain's DNS to Cloudflare, and the email records a domain with no email of its own starts with.
* [Building Firebase Apps in Google Antigravity IDE](https://github.com/ImmuneMoon/Building-Firebase-Apps-in-Google-Antigravity-IDE) - The Firebase CLI, functions and the emulators.

---

<!-- guide:start -->

Throughout, replace `example.com` and the other example names with your own.

## Contents

1. [How It Fits Together](#1-how-it-fits-together)
2. [Find or Make Your Account](#2-find-or-make-your-account)
3. [Add Your Domain](#3-add-your-domain)
4. [Add the DNS Records](#4-add-the-dns-records)
5. [Wait for Verified](#5-wait-for-verified)
6. [Add DMARC by Hand](#6-add-dmarc-by-hand)
7. [One Quota Per Account](#7-one-quota-per-account)
8. [Make a Sending-Only Key](#8-make-a-sending-only-key)
9. [Send From Your Server](#9-send-from-your-server)
10. [Send a Test Email](#10-send-a-test-email)
11. [Troubleshooting](#11-troubleshooting)
12. [Sources](#12-sources)

---

## 1. How It Fits Together
- **Your app queues each email** as a document in a Firestore collection, such as `mail`, rather than sending it straight away.
- **A small server function** notices each new document, sends the email through **Resend's API**, and writes the result back onto the document.
- **Resend sends from your own domain,** which DNS records prove you own. Mail then arrives as from `notices@example.com`, and is far less likely to land in spam.

Queuing first means a slow or failed send never holds up your app, and every email leaves a record you can check.

---

## 2. Find or Make Your Account
Sign up at Resend, or sign in. **Try signing in with Google before making a new account:** the owner of this setup had made one earlier and forgotten it. Signing in with Google found that account, with no domains in it yet.

If your business runs more than one site, check whether another one already uses an account before you make a second. The free quota belongs to the account (**Section 7**).

---

## 3. Add Your Domain
In Resend, go to **Domains**, then **Add domain**.

- **Domain:** Resend suggests a subdomain such as `updates.example.com`. You can use your main domain instead. This setup did, because its code already sent from an address on the main domain.
- **Region:** **North Virginia (us-east-1)** is the default. Pick the one nearest most of your users if you prefer.
- **Advanced options:** leave **Custom Return-Path** at its default, `send`.
- **Click and open tracking:** leave both **off** if your Privacy Policy promises no tracking, as this setup's does. Tracking rewrites links and adds an invisible image to each email.

---

## 4. Add the DNS Records
Resend now shows the DNS records that prove you own the domain. If your DNS is at Cloudflare, it offers **Auto configure** or **Manual setup**.

**Which to choose:**
- **Manual setup, if your domain carries anything else that matters,** such as your website, a server, downloads or certificates. Auto configure, which uses the Domain Connect standard, gives Resend **write access to your whole DNS zone**, and Resend's docs don't say how far that access reaches. Typing the records in yourself took about five minutes for three records, and lets you check each one first.
- **Auto configure, for a domain that carries little else.** It's the quickest, and the first site here used it.

**Auto configure:**
1. Choose **Auto configure**.
2. Sign in to Cloudflare, and approve Resend's request.
3. Resend adds the records itself.

Within about a minute, public DNS showed:
- a **DKIM** TXT record at `resend._domainkey`;
- a `send` subdomain pointing at Resend's sending servers, with its own **SPF** and **MX** records.

**Your existing SPF record doesn't clash.** The main domain here already had an SPF record, for the hosting platform's own sign-in emails. Resend's records live on the `send` subdomain, so the two don't conflict.

The domain then shows **Pending** while Resend checks the records.

**Manual setup** works with any DNS host, and keeps Resend out of your DNS settings. The second site's domain also carried its website, a game server, downloads and certificates, and had a strict DMARC record and an old "no DKIM" record from when it sent no email. So each existing record was checked before anything changed.

**The records can differ between domains.** The second site, added later, was asked for different records from the first:
- two **CNAME** records, `send` and `rsend`, pointing at Resend's own hosts (`rsend` carries the return address that bounces go to);
- the **DKIM** TXT record at `resend._domainkey`.

Copy exactly what Resend lists for your domain. In Cloudflare, open your domain, then **DNS**, then **Records**:
1. **Add record:** type **CNAME**, name `send`, and the target Resend shows. **Click the orange cloud so it reads DNS only,** then **Save**.
2. Do the same for `rsend`.
3. **Add record:** type **TXT**, name `resend._domainkey`, and the whole DKIM key as its content.
   > **The key looks cut short on Resend's page,** ending in `[...]`. Use the page's copy button, which copies the whole key.

**Check the records are public** before waiting on Resend. In PowerShell:

```powershell
Resolve-DnsName send.example.com -Type CNAME -Server 1.1.1.1
Resolve-DnsName resend._domainkey.example.com -Type TXT -Server 1.1.1.1
```

- **Went well:** the CNAME check shows a row whose `NameHost` is the target Resend gave you, and the TXT check shows your key under `Strings`.
- **Only an `SOA` row, with no `CNAME` or `TXT` row** (or the error `DNS name does not exist`): the record isn't there yet, or its name has a typo. Check it in Cloudflare.
- **The window** can be closed afterwards.

Resend showed **DNS verified** about 4 minutes later. Each record then turned from **Pending** to **Verified** over the next few minutes.

---

## 5. Wait for Verified
It took **4 minutes** here. The domain's page lists the steps as they happen: **Domain added**, **DNS verified** (3 minutes later), and **Domain verified** (1 minute after that).

- **The Records tab** shows DKIM and SPF as **Auto Verified**, with Cloudflare as the provider.
- **Resend Forge** shows as **Ready**. It's Resend's newer sending setup, which routes mail itself once your domain has a good reputation. There's nothing to set.

---

## 6. Add DMARC by Hand
Resend lists a **DMARC** record as **Recommended**, but **Auto configure didn't add it**. You can send without one, but large inbox providers expect one from bulk senders, so add it. **Add it before your first test email** (**Section 10**): without it, Gmail reports that email's DMARC as FAIL.

In Cloudflare, open your domain, then **DNS**, then **Records**, then **Add record**:
- **Type:** TXT.
- **Name:** `_dmarc`.
- **Content:** `v=DMARC1; p=none;` (Resend's suggested starting value).
- **TTL:** Auto.

> **Clicking TXT selected TLSA instead?** Cloudflare's long type list can jump. Type `TXT` into the opened list, then click it.

Public DNS showed the record within 15 seconds.

- **`p=none` only reports; it never blocks mail.** It's the usual place to start.
- Resend suggests moving to `p=quarantine`, then `p=reject`, once all your real mail passes. Its DMARC page also shows how to add a `rua` address for reports.
- **Already have a strict DMARC record?** Keep it, and don't add a second one: a domain can have only one. A domain set up to send no email, with DMARC `p=reject` (and even strict DKIM alignment, `adkim=s`) and SPF `-all` on the main domain, still worked here. DMARC passes on Resend's DKIM signature, which is made with your own domain, and Resend's SPF lives on the `send` subdomain.
- **An old "no DKIM" record can stay too.** A domain that sent no email may have one at `_domainkey.example.com`. A DKIM check looks up only `<selector>._domainkey.example.com`, here `resend._domainkey.example.com`, so it never reads the old one. Resend verified the domain with it still in place. Removing it is optional.

---

## 7. One Quota Per Account
Resend's free plan allows **100 emails a day and 3,000 a month for the whole account**, not per domain. Its Pro plan has no daily limit, at $20 a month for 50,000 a month (check Resend's pricing page for current terms).

**Two sites sharing one free account must split it.** This setup's owner chose to split the daily cap rather than pay for Pro:
- this app sends at most **45 a day**;
- any more wait for the next day.

**If you promise a notice period,** count it from the day each person's email is actually sent, not from the day it was queued. Then a delay never shortens anyone's notice.

---

## 8. Make a Sending-Only Key
Your server needs an API key that can only send.

1. In Resend, go to **API keys**, then **Create API key**.
2. **Permission:** **Sending access**. The other choice, **Full access**, can also change your domains and keys.
3. **Domain:** just this app's domain. The default is **All domains**.
4. Choose **Add**. The key appears once, on your screen only. Copy it straight into the next step.

**Store it as a Cloud Functions secret.** In PowerShell, in your project's folder:

```powershell
firebase functions:secrets:set RESEND_API_KEY
```

- **Paste with a single right-click,** then press **Enter**. The prompt hides what you type, and **Ctrl+V** can paste nothing.
- **Went well:** `Created a new secret version .../versions/1`.
- **If it asks to redeploy your functions and destroy the stale version,** answer **No** if you're changing several settings at once. **Yes** redeploys straight away, before your other changes. Deploy yourself when everything's ready (**Section 9**).
- **The window** can be closed afterwards. The key went straight into Google's Secret Manager.

---

## 9. Send From Your Server
**Why not the email extension:** Firebase's "Trigger Email from Firestore" extension used to do this job. Its installer now warns that Firebase Extensions shut down on March 31, 2027. A 60-day notice system built on it would stop working within months. So this setup answered nothing to the installer's **Continue?** prompt, closed the window, and installed nothing. A short function of your own does the same work.

This function:
- runs when a new document appears in `mail`;
- sends it with Resend's API, using the document's ID as Resend's **`Idempotency-Key`**, so a retry within 24 hours never sends a second copy;
- **retries** rate limits (`429`) and Resend's own outages (`5xx`);
- **records** a permanent failure, such as a bad address, on the document and leaves it;
- runs **one at a time**, well under Resend's limit of 10 requests a second.

```ts
// functions/src/send-email.ts: sends each queued email through Resend's API.
import { onDocumentCreated } from 'firebase-functions/v2/firestore';
import { defineSecret } from 'firebase-functions/params';

const RESEND_API_KEY = defineSecret('RESEND_API_KEY');
const RESEND_SEND_URL = 'https://api.resend.com/emails';

// The queued document's shape: the same as the old "Trigger Email" extension used.
export type QueuedEmail = {
  to: string | string[];
  from: string;
  replyTo?: string;
  message: { subject: string; text?: string; html?: string };
};

// Worth retrying: rate limits, Resend's own outages, and a duplicate still in flight.
// A 409 for a reused key with a changed email is permanent.
function isTemporary(status: number, errorName: string) {
  if (status === 409) return errorName !== 'invalid_idempotent_request';
  return status === 429 || status >= 500;
}

// Sends one email. Resolves Resend's email ID, or throws: a temporary failure throws
// so the platform retries; a permanent one resolves to an error to record.
export async function sendViaResend(emailId: string, email: QueuedEmail, apiKey: string) {
  const response = await fetch(RESEND_SEND_URL, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${apiKey}`,
      'Content-Type': 'application/json',
      // The queued document's ID: a retry within 24 hours never sends a second copy.
      'Idempotency-Key': emailId,
    },
    body: JSON.stringify({
      from: email.from,
      to: email.to,
      reply_to: email.replyTo,
      subject: email.message.subject,
      text: email.message.text,
      html: email.message.html,
    }),
  });
  const body = await response.json().catch(() => ({}));
  if (response.ok) return { state: 'SENT' as const, resendId: String(body.id) };
  if (isTemporary(response.status, String(body.name ?? ''))) {
    throw new Error(`Resend answered ${response.status}; retrying`);
  }
  return { state: 'ERROR' as const, error: `${response.status}: ${body.message ?? ''}` };
}

export const sendQueuedEmail = onDocumentCreated(
  {
    document: 'mail/{emailId}',
    secrets: [RESEND_API_KEY],
    retry: true, // temporary failures are tried again
    maxInstances: 1, // one at a time, well under Resend's request rate
    concurrency: 1,
  },
  async (event) => {
    const snapshot = event.data;
    if (!snapshot || snapshot.get('delivery.state')) return; // already handled
    const email = snapshot.data() as QueuedEmail;
    const apiKey = RESEND_API_KEY.value();
    const result = await sendViaResend(event.params.emailId, email, apiKey);
    await snapshot.ref.update({ delivery: { ...result, at: new Date().toISOString() } });
  },
);
```

Export it from your functions' entry file, such as `functions/src/index.ts`:

```ts
export { sendQueuedEmail } from './send-email';
```

**Deploy it.** In PowerShell, in your project's folder:

```powershell
firebase deploy --only functions:sendQueuedEmail --force
```

- **`--force` is needed** because the function retries on failure. Without it, the deploy stops with `Pass the --force option to deploy functions with a failure policy`.
- **Went well:** it ends with `Deploy complete!`.
- **The window:** keep it open until it's back at the prompt. A deploy takes a few minutes, and closing the window can stop it. If you open a new window, `cd` into your project's folder first.

---

## 10. Send a Test Email
Add one document by hand. In the Firebase console, open **Firestore Database**, then the `mail` collection (create it if it isn't there), then **Add document**, with these fields:

| Field | Type | Example |
|---|---|---|
| `to` | string | your own address |
| `from` | string | `Notices <notices@example.com>` |
| `replyTo` | string | an address that reaches you |
| `message` | map | with `subject` and `text`, both strings |

**Went well:** within seconds, the document gains a `delivery` field with `state: "SENT"` and Resend's email ID, and the email arrives.

- **`state: "ERROR"`:** the `error` field says why, such as a bad address or a sender on a domain that isn't verified.
- **No `delivery` field after a minute:** check the function's logs in the Firebase console, under **Functions**.

**Check that the email passed,** especially if your domain has a strict DMARC record (**Section 6**). In Gmail, open the message, choose the three dots at the top right of the message, then **Show original**. It opens in a new tab.
- **Went well:** **SPF: PASS**, **DKIM: 'PASS'** with your own domain, and **DMARC: 'PASS'**. One site got all three with a strict DMARC record (`p=reject`, `adkim=s`, `aspf=s`) and SPF `-all` on the main domain left unchanged. Its email landed in the inbox one second after sending.
- **The Return-Path** shows Resend's subdomain, such as `rsend.example.com`. That's expected: it's where bounces go.
- **DMARC says FAIL, while SPF and DKIM pass:** usually there was no DMARC record yet when the email was sent. One site's test went out 40 minutes before its DMARC record did. In **Show original**, look at the raw `Authentication-Results` header: with no `dmarc=` entry in it, there was no record to check, and Gmail's summary shows that as FAIL. Add the record (**Section 6**), and check a later email the same way.
- **DKIM says FAIL:** check the DKIM record holds the whole key (**Section 4**), and that the `from` address is on your verified domain.

Once it works, have your app create documents in `mail` the same way.

---

## 11. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| The domain stays **Pending** | The records aren't in public DNS yet, or were typed wrong | Wait a few minutes. With manual setup, compare each record with Resend's list exactly (**Section 4**) |
| Clicking **TXT** in Cloudflare chose **TLSA** | The long type list jumped | Type `TXT` into the open list, then click it (**Section 6**) |
| `HTTP Error: 400` or an empty secret after `secrets:set` | **Ctrl+V** pasted nothing | Run it again, and paste with a right-click (**Section 8**) |
| Deploy stops: **Pass the --force option** | The function retries on failure | Add `--force` (**Section 9**) |
| `delivery.state` is **ERROR** with a 403 | The key can't send for that domain, or the sender isn't on a verified domain | Check the key's domain and the `from` address (**Section 8**) |
| Emails stop partway through a day | The account's daily quota is used up | Wait for the reset at midnight UTC, or lower each site's daily share (**Section 7**) |
| Mail lands in spam | No DMARC record, or a new domain with no reputation yet | Add DMARC (**Section 6**), and keep emails to people who expect them |

---

## 12. Sources

**Resend**
- [Send email (API)](https://resend.com/docs/api-reference/emails/send-email)
- [API introduction and rate limits](https://resend.com/docs/api-reference/introduction)
- [Errors](https://resend.com/docs/api-reference/errors)
- [API keys](https://resend.com/docs/dashboard/api-keys/introduction)
- [DMARC](https://resend.com/docs/dashboard/domains/dmarc)
- [Pricing](https://resend.com/pricing)

**Firebase**
- [Trigger Email from Firestore (Extensions Hub, with the shutdown notice)](https://extensions.dev/extensions/firebase/firestore-send-email)
- [Cloud Firestore triggers for Cloud Functions](https://firebase.google.com/docs/functions/firestore-events)
- [Configure your environment (secrets)](https://firebase.google.com/docs/functions/config-env)
- [Retry asynchronous functions](https://firebase.google.com/docs/functions/retries)

**Cloudflare**
- [Create DNS records](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/)

<!-- guide:end -->

## ☕ Support the Project

If you find this project helpful and want to support further development by Fulllion Creative Works, consider leaving a tip!

* [Donate via PayPal](https://www.paypal.com/donate/?hosted_button_id=LCDZX75HR4CLC)
* [Support on Ko-fi](https://ko-fi.com/fulllion)

---
© 2026 Fulllion Creative Works. All rights reserved.
