# Azure Static Website — Matías Dutli Portfolio

Personal portfolio website hosted on **Azure Storage Account** (`$web` static website hosting). Built to showcase skills in Microsoft Azure, IT Support, and Cloud Computing while transitioning into an IT career.

🔗 **Live site:** https://matiasportfolio01.z1.web.core.windows.net/

---

## 🎯 What this project demonstrates

- Creating and configuring an **Azure Storage Account**
- Using **blob containers** (`$web`) to serve web content
- Enabling **static website hosting** (index document + custom error page)
- Publishing a publicly accessible site with no traditional web server

## 🛠️ Tech & services

| Component | Details |
|-----------|---------|
| **Azure Storage Account** | Standard, LRS, Switzerland North region |
| **Static Website Hosting** | `$web` container, custom index + 404 page |
| **Frontend** | HTML5 + CSS3, vanilla JavaScript (no frameworks) |
| **Extras** | Light/dark mode, simulated Azure CLI terminal, deployment diagram |

## 📐 How it works (architecture)

```
User (browser)
      │  HTTPS request
      ▼
Azure Storage Account
      │
      ▼
$web container  ──►  index.html / styles.css / 404.html
```

Azure Blob Storage is designed to store files, but with *static website hosting* enabled it serves those files as a website. There is no running server — files are delivered directly from storage, which makes hosting extremely cheap.

## 📋 Steps taken

1. Create a **Resource Group** (`rg-portfolio-web`) to group the resources.
2. Create a **Storage Account** (Standard / LRS / Switzerland North).
3. Enable **Static website** under *Data management*, with `index.html` as the index document and `404.html` as the error page.
4. Upload the site files (`index.html`, `styles.css`, `404.html`) to the `$web` container.
5. Verify the live site at the **Primary endpoint**.

### CLI alternative (Azure CLI)

The same steps can be automated from the command line:

```bash
# Enable static website hosting
az storage blob service-properties update \
  --account-name matiasportfolio01 \
  --static-website \
  --index-document index.html \
  --404-document 404.html

# Upload files to the $web container
az storage blob upload-batch \
  --account-name matiasportfolio01 \
  --source . \
  --destination '$web'
```

## 💡 Concepts learned (AZ-900)

- **Resource Groups** as a logical grouping and lifecycle unit
- **Storage redundancy** options: LRS, ZRS, GRS, GZRS
- The difference between **storing** files (blobs) and **serving** web content from storage
- Cost model: you pay for storage and transfer, with no server cost

## 🧹 Cleaning up resources

To avoid charges, all resources are removed by deleting the Resource Group:

```bash
az group delete --name rg-portfolio-web --yes
```

---

*Personal project · AZ-900 certification prep · 2026*
