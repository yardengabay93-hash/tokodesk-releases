<p align="center"><a href="https://tokodesk.com"><img src="main-en.webp" width="860" alt="Tokodesk with WhatsApp and Gmail open side by side"></a></p>

<h1 align="center">Tokodesk</h1>
<p align="center">All your business chats in one window, with your customers next to them.</p>
<p align="center"><a href="https://tokodesk.com"><b>Website</b></a> &nbsp; <a href="https://github.com/yardengabay93-hash/tokodesk-releases/releases/latest/download/Tokodesk-Setup.exe"><b>Download for Windows</b></a> &nbsp; <a href="README.he.md"><b>עברית</b></a></p>

## About the project

Small businesses talk to customers on WhatsApp, by mail and on Facebook, all at once. Messages end up in different tabs and phones, and someone is always left waiting.

Tokodesk is a desktop program that opens those apps in one window. It counts the unread messages, shows how long people have been waiting, and keeps customers, reminders and price quotes beside the chats.

## What it does

### See who is waiting

Every app with unread messages, the longest wait first.

<img src="waiting-en.webp" width="640" alt="List of apps with waiting messages and waiting time">

### Follow each customer

Each customer has a card with a phone number, an amount, notes and a date to call back. Cards move through four stages: new lead, quote sent, won and lost. Lists can be imported, and exported to Excel.

<img src="people-en.webp" width="760" alt="Customer board with four stages">

### Send a price quote from the chat

Fill in a few lines, and the quote goes into the open chat or into a PDF. You read it and press send.

<img src="quote-en.webp" width="640" alt="Price quote window">

### Answer faster

Replies you write again and again are kept in one place, and can greet by the time of day and the customer's name.

<img src="replies-en.webp" width="560" alt="Quick replies">

### Lock it when you step away

A PIN when the program opens and after a break.

<img src="lock-en.webp" width="420" alt="Lock screen">

### Also inside

- Split screen with two apps
- Workspaces for separate businesses, or for work and home
- One search box for customers, apps, quotes and tools
- Sleeping mode that turns off notifications and sounds
- WhatsApp to a new number without saving a contact
- Encrypted backup
- Eight languages: English, Hebrew, Spanish, French, German, Portuguese, Russian and Arabic

## How it is built

| Part | How it works |
|---|---|
| Program | Built with Electron, for Windows and Linux |
| Accounts | Every account has its own separate storage, so two accounts of the same app do not mix |
| Saved data | Kept on your computer. Encrypted with a key held by Windows, and on Linux where the system has a keyring |
| Backup | One file, encrypted with your password (AES-256-GCM) |
| PIN | Only a scrypt hash is saved, never the PIN itself |
| Permissions | You choose which app may use the camera, microphone and location |
| Updates | New versions are downloaded from this page |

Tokodesk never sends a message by itself. It can write a reply in the message box, and you press send.

## How it grew

| Version | What was added |
|---|---|
| **0.12.0** | Free Basic plan, app lock with a PIN, app permissions, encrypted data and backup, drag to reorder, first Linux version |
| **0.11.0** | New design for "Who's waiting" and Settings, six more languages |
| **0.10.0** | Apps in one window, several accounts side by side, split screen, waiting times, customers and reminders, saved replies, price quotes with PDF, search |

All versions are under [Releases](https://github.com/yardengabay93-hash/tokodesk-releases/releases).

## Download

| System | File |
|---|---|
| Windows 10 and 11 | [Tokodesk-Setup.exe](https://github.com/yardengabay93-hash/tokodesk-releases/releases/latest/download/Tokodesk-Setup.exe) |
| Ubuntu and Debian (early version) | [Tokodesk-linux.deb](https://github.com/yardengabay93-hash/tokodesk-releases/releases/latest/download/Tokodesk-linux.deb) |
| Other Linux (early version) | [Tokodesk-linux.AppImage](https://github.com/yardengabay93-hash/tokodesk-releases/releases/latest/download/Tokodesk-linux.AppImage) |

Tokodesk is new and does not have a paid signing certificate yet, so Windows says the publisher is unknown. Download it only from this page or from [tokodesk.com](https://tokodesk.com).

## Plans

| | Basic | Advanced |
|---|---|---|
| Price | Free | $5.55 a month, or $49 a year |
| Apps | Unlimited | Unlimited |
| Accounts per app | 1 | Unlimited |
| Customers, reminders, quick replies | Yes | Yes |
| App lock and encrypted backup | Yes | Yes |
| Price quotes and PDF | No | Yes |
| Computers per license | No license needed | Up to 2 |

The first 30 days include everything in Advanced, with no card. Tax may be added at checkout.

## Contact

Questions and ideas: [info@tokodesk.com](mailto:info@tokodesk.com)

This page holds the installers. The source code is not published. See the [privacy policy](https://tokodesk.com/privacy.html) and the [terms of use](https://tokodesk.com/terms.html).

<sub>Tokodesk is an independent product and is not affiliated with the services shown. WhatsApp, Gmail, Facebook, Windows and Linux are trademarks of their owners. People and businesses in the pictures are invented.</sub>
