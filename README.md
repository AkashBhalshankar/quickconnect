# QuickConnect

### Meet. Scan. Connect.

QuickConnect makes it easy to share the right contact details after an introduction. Create a digital business card, show its QR code, and let people save your details directly to their contacts.

**[Open QuickConnect](https://akashbhalshankar.github.io/quickconnect/)**

## Why QuickConnect?

Paper cards get lost, and typing contact details takes time. QuickConnect gives you one shareable card that you can update whenever your role, links, or event details change. It is designed for networking events, conferences, job fairs, client meetings, and everyday introductions.

## Features

- **Personalized card:** Add your name, role, organization, bio, photo, phone, WhatsApp, email, website, address, LinkedIn, GitHub, and event details.
- **Live preview:** See your card update as you edit.
- **QR sharing:** Generate a QR code containing your contact details and download it to share.
- **Save contact:** Export your details as a vCard (`.vcf`) for an easy add-to-contacts flow.
- **Installable app:** Install QuickConnect on supported devices and use its cached app shell.
- **Responsive layout:** Use it on desktop or mobile.

## Getting started

1. Open the [QuickConnect live site](https://akashbhalshankar.github.io/quickconnect/).
2. Select **Edit details** and customize your card.
3. Open **QR** to show or download your code, or save your contact as a vCard.
4. Install QuickConnect from your browser if the install option is available.

## Your data

Your edited details and optional profile photo are saved in your browser on your device; they are not synced to an account. Clearing the browser's site data will remove the saved copy. The QR code contains the contact details used to build your vCard, so check what you have entered before sharing it.

## Run locally

No build step or package installation is required. From this folder, start a local static server:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). A local server lets the service worker and install features work in browsers that require a secure context.

## Built with

Vanilla HTML, CSS, and JavaScript, with a web app manifest and service worker. QR generation uses QRCode.js from a CDN.

## Deployment

The site is hosted with GitHub Pages from the `main` branch at the repository root.

**Live site:** https://akashbhalshankar.github.io/quickconnect/
