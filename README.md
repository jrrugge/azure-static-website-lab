# Static website on Azure Blob Storage

**Goal:** a public website with no server to build, patch or pay for (a model known as PaaS). Azure Blob Storage holds the files and serves them over HTTPS.

## Video walkthrough

Watch the video recording [here](https://www.loom.com/share/94f784cf94b944a6a50c969b9dfc3545)

**Time:** 6 minutes | **Cost:** under $0.01 a month | **Built with:** Azure portal, Blob Storage, HTML

**Live site:** [Link](https://stlab01jrugge.z13.web.core.windows.net/) (I remove the site between builds, so this link may be offline.)

## Service description

Blob Storage is Azure's file storage service. It scales to petabytes, there are no servers to manage, and you pay only for what you use.

## Business use case

Take an online shop for example. It could serve its product photos from Blob Storage, back up its order database there every night, and move old invoices to cheaper archive storage. Companies also use it for logs, and for the data behind reporting and AI.

In this lab, I use it to host a static website.

---

## Architecture

![Azure hierarchy: a subscription contains a resource group, which contains a storage account with the static website endpoint and the $web container holding index.html and 404.html](images/architecture.png)

| Piece | What it does |
| --- | --- |
| Subscription | The top level here: where the lab is billed and access is managed |
| Resource group | Holds everything in the lab, so one delete removes it all |
| Storage account | Stores the files and provides the public web address |
| `$web` container | The folder Azure serves the website from |
| Blobs | The files themselves: `index.html` and `404.html` |

**Why Blob Storage?** The page is the same for every visitor, so it needs no server. Azure runs the platform, and I only manage the content.

---

## Cost

There is no server, so nothing is billed by the hour. You pay only for what the site stores and serves.

| What you pay for | Approximate price | This lab |
| --- | --- | --- |
| Storage | $0.02 per GB a month | Two tiny files, close to $0 |
| Uploads | $0.05 per 10,000 | 2 files, close to $0 |
| Page views | $0.004 per 10,000 file reads | Close to $0 |
| Data sent to visitors | First 100 GB a month free, then about $0.09 per GB | $0 |
| **Total** | | **Under $0.01, even if left running for a month** |

**Production would cost more:** Azure Front Door Standard, for a custom domain with HTTPS, starts at $35 a month plus usage.

*Estimates in US dollars for East US, Hot tier, LRS, checked December 2026. See the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) for current prices.*

---

## Before you start

- An active Azure subscription (the free tier is fine)
- A text editor such as VS Code (recommended) or Notepad

| Setting | Value |
| --- | --- |
| Resource group | `rg-lab01-jrstaticwebsite` |
| Region | East US |
| Storage account | `stlab01jrugge` (use your own: 3-24 characters, lowercase letters and numbers only, unique across Azure) |

---

## Build it

1. **Create the resource group.** In the [Azure portal](https://portal.azure.com), go to **Resource groups** → **Create**, and use the name and region above.
   *Why: it keeps the lab in one place for easy clean-up.*

2. **Create the storage account.** Go to **Storage accounts** → **Create**. Choose your resource group, **Standard** performance and **Locally-redundant storage (LRS)**.
   *Why: LRS is the cheapest option, which suits a lab.*

3. **Turn on static website hosting.** In the storage account, go to **Data management** → **Static website** → **Enabled**. Set the index document to `index.html` and the error document to `404.html`, then **Save**.
   *Why: it is off by default. Saving creates the `$web` container and your public address.*

4. **Copy the primary endpoint.** Mine is `https://stlab01jrugge.z13.web.core.windows.net/`.
   *Why: this is your website's address.*

5. **Upload the site.** Go to **Data storage** → **Containers** → **`$web`** → **Upload**, and add [`index.html`](index.html) and [`404.html`](404.html).
   *Why: Azure only serves files from `$web`.*

---

## Prove it works

| Test | Expect |
| --- | --- |
| Open the primary endpoint | "Hello from the Cloud!", with "Static website on Azure Blob Storage" on the browser tab |
| Add `/missing` to the end of the address | "Page not found" |

The home page, live on its public Azure address:

![Browser showing the Hello from the Cloud page at stlab01jrugge.z13.web.core.windows.net](images/live-website.png)

A page that does not exist shows the custom error page:

![Browser showing the Page not found message at stlab01jrugge.z13.web.core.windows.net/missing](images/error-page.png)

---

## If something goes wrong

| Problem | Fix |
| --- | --- |
| 404 on the home page | Check the file is in `$web` and named exactly `index.html`. Names are case-sensitive. |
| Azure's default "The requested content does not exist" page appears instead of mine | Upload `404.html` to `$web`, then set it as the error document path under **Static website**. |
| Storage account name is taken | Add numbers to the end, for example `stlab01jrugge99`. |

---

## Security and production notes

- **Everything in `$web` is public.** Never upload secrets or private files there.
- **Production would add** a custom domain with HTTPS through Azure Front Door, Terraform instead of portal clicks, and a pipeline to publish changes.

---

## Clean up

Go to **Resource groups** → `rg-lab01-jrstaticwebsite` → **Delete resource group**, type the name and confirm. This permanently deletes everything in the lab.

---

*Based on "Lab 01: Hosting Your First Static Website in Azure" by Jhante Charles.*
