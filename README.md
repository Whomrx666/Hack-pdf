# Hack-pdf
![hack-pdf preview](hack-pdf.jpg)

<p align="center">
  <strong>Advanced PDF Penetration Testing Framework</strong><br>
  <em>"Weaponize the document, expose the flaw." – Mr.X</em>
</p>

## Introduction
Hack-pdf is an advanced PDF penetration testing framework designed for authorized red-team engagements and ethical security research. It generates a comprehensive suite of **48+ malicious PDF test files** covering a wide range of attack vectors — from URI actions, JavaScript execution, and form submission, to XXE, CSP bypass, NTLM credential theft, and modern CVE-based exploits. With a sleek cyberpunk terminal interface, built-in obfuscation engine, and callback automation, Hack-pdf streamlines PDF-based vulnerability testing on **Termux (Android)**, Linux, Windows, and Kali Linux — **no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Hack-pdf.git
$ cd Hack-pdf
$ python3 install.py
```
## Run manually
```
$ python3 hack-pdf.py
```

> **Note:** You must set a valid callback URL (e.g., Burp Collaborator, Interactsh, or your own listener) inside the tool before generating PDFs. Use menu option **4** to configure it.

## Features
- **48+ Malicious PDF Generators** – Covers URI, Launch, GoToR, GoToE, SubmitForm, ImportData, XFA, JavaScript, XXE, RichMedia, and more.
- **Cyberpunk Terminal UI** – Neon colors, animated banners, and a clean interactive menu powered by `rich`.
- **4-Level Obfuscation Engine** – Name hex-encoding, string octal/hex encoding, JS bracket notation, FlateDecode stream compression, and base64 JS staging.
- **Callback URL Automation** – Set once, all PDFs phone home to your listener.
- **CVE Coverage** – Includes payloads for CVE-2018-4993, CVE-2019-7089, CVE-2017-10951, CVE-2014-8452/8453, CVE-2024-4367, CVE-2022-28244, CVE-2018-5158, CVE-2025-66516, and more.
- **NTLM Credential Theft** – UNC path payloads for SMB authentication capture.
- **Termux Optimized** – Runs flawlessly on Android with no root.
- **PDF Descriptions Viewer** – Built-in documentation for every test case.
- **Ethical Guardrails** – Authorization confirmation prompt on startup.

## Modules Overview
| #      | Module                    | Description |
|--------|---------------------------|-------------|
| 01     | GoToE UNC                 | CVE-2018-4993 – /GoToE action with UNC path (NTLM callback) |
| 1.1    | GoToE HTTPS               | CVE-2018-4993 – /GoToE action with HTTPS URL |
| 02     | XFA Submit                | XDP submit event exfiltrates form data |
| 03     | JS OpenAction             | /OpenAction calls app.openDoc() on remote URL |
| 04     | XFA XSLT                  | CVE-2019-7089 – XFA external XSLT stylesheet (UNC) |
| 05     | URI Action                | /URI action triggers DNS/HTTP request |
| 06     | Launch Action             | /Launch action with external URL |
| 07     | GoToR Remote              | /GoToR remote PDF loading |
| 08     | SubmitForm HTML           | /SubmitForm with HTML flags (form data leak) |
| 09     | ImportData                | /ImportData external data import |
| 10     | Foxit getURL              | CVE-2017-10951 – Foxit this.getURL() JS callback |
| 11     | EICAR                     | EICAR test file – AV detection string |
| 12     | FormCalc Post             | CVE-2014-8453 – XFA FormCalc Post() exfil |
| 13     | CRLF Injection            | XFA submit CRLF via textEncoding header |
| 14     | ImageMagick SVG           | Shell injection via authenticate attr (polyglot) |
| 15     | FormCalc Header Inject    | FormCalc Post() with custom headers |
| 16     | GotoE JS URI              | Browser XSS via javascript: URI |
| 17     | XMLData XXE               | CVE-2014-8452 – XMLData.parse() XXE |
| 18     | Annot Inject              | PortSwigger – duplicate /A JS action |
| 19     | PV Auto-fire              | /AA /PV Screen annotation auto-fires JS |
| 20     | PC Close                  | /AA /PC annotation fires JS on page close |
| 21     | SubmitForm PDF            | Flags 256 exfiltrates entire PDF |
| 22     | submitForm PDF            | this.submitForm() with cSubmitAs PDF |
| 23     | Widget Btn                | Invisible /Btn widget covers page, JS on click |
| 24     | Widget Tx                 | /Tx widget submitForm() POST (blind SSRF) |
| 25     | Text Extraction           | getPageNthWord() rendered text exfiltration |
| 26     | Mouseover                 | /AA /E mouseover annotation JS trigger |
| 28     | URI Hijack                | Unescaped parens inject /URI URL hijacking |
| 29     | FontMatrix RCE            | CVE-2024-4367 – Type1 FontMatrix breakout (PDF.js) |
| 30     | XObject Stream            | External XObject /FS /URL silent callback |
| 31     | Thread Action             | /S /Thread action with remote FileSpec |
| 32     | Launch Print              | /Launch /Win /O /print forces remote fetch |
| 33_1   | JS submitForm             | Acrobat JS – this.submitForm() |
| 33_2   | JS getURL                 | Acrobat JS – this.getURL() |
| 33_3   | JS launchURL              | Acrobat JS – app.launchURL() |
| 33_4   | JS getURLData             | Acrobat JS – app.media.getURLData() |
| 33_5   | SOAP connect              | Acrobat JS – SOAP.connect() |
| 33_6   | SOAP request              | Acrobat JS – SOAP.request() |
| 33_7   | importDataObject          | Acrobat JS – this.importDataObject() |
| 33_8   | JS openDoc                | Acrobat JS – app.openDoc() |
| 33_9   | Fetch API                 | PDF.js/browser – fetch() Web API callback |
| 33_10  | XHR                       | PDF.js/browser – XMLHttpRequest callback |
| 33_11  | Image Beacon              | PDF.js/browser – new Image() request |
| 33_12  | WebSocket                 | PDF.js/browser – WebSocket callback |
| 33_13  | RSS addFeed               | Adobe 0-day – RSS.addFeed() callback |
| 33_14  | ReadFile + SOAP           | Adobe 0-day – file read + SOAP exfil chain |
| 33_15  | Staged Loader             | Adobe 0-day – base64 JS staged in /Tx /V |
| 34_1   | UNC XObject               | Image XObject with UNC path (NTLM) |
| 34_2   | UNC GoToR                 | /GoToR action with UNC FileSpec |
| 34_3   | UNC Thread                | /Thread action with UNC FileSpec |
| 34_4   | UNC URI                   | /URI action with UNC path |
| 34_5   | UNC submitForm            | this.submitForm() with UNC path |
| 34_6   | UNC getURL                | this.getURL() with UNC path |
| 34_7   | UNC launchURL             | app.launchURL() with UNC path |
| 34_8   | UNC SOAP                  | SOAP.connect() with UNC path |
| 34_9   | UNC openDoc               | app.openDoc() with UNC path |
| 35     | Names JS                  | /Names /JavaScript catalog auto-execute |
| 36     | XMP XXE                   | CVE-2016-2175 – XXE in /Metadata XMP stream |
| 37     | XFA XXE                   | CVE-2017-9096 – XXE in /AcroForm /XFA stream |
| 38     | Silent DNS                | CVE-2020-29075 – catalog /AA silent callback |
| 39     | CSP Bypass                | CVE-2022-28244 – RichMedia embedded HTML/JS |
| 40     | PostScript Inject         | CVE-2018-5158 – /FunctionType 4 PS JS injection |
| 41     | URI Auto-nav              | CVE-2018-20065 – /OpenAction /URI silent nav |
| 42     | OOB XXE                   | CVE-2025-66516 – OOB %xxe; param entity in XFA |
| 43     | Annot XSS                 | CVE-2025-70401 – <img> in Text annotation /T XSS |
| 44     | LO Expand                 | CVE-2024-12426 – vnd.sun.star.expand env leak |
| 45     | OCG Trigger               | CVE-2025-59803 – OCG /AA JS during signing |
| 46     | jsPDF Inject              | CVE-2026-25755 – jsPDF addJS() object injection |
| 47     | PDF 2.0 AF                | Associated Files with embedded HTML/JS |
| 48     | XFA SOAP                  | XFA SOAP submit with initialize event |

## Instructions
1. **Install** the tool using the commands above.
2. **Run** `python3 hack-pdf.py` after installation.
3. **Confirm authorization** – accept the legal disclaimer on startup.
4. **Set your callback URL** – use menu option `4` (e.g., `https://your-collaborator.oastify.com`).
5. **Generate PDFs**:
   - Option `1` – Generate all 48+ PDFs at once.
   - Option `2` – Generate a specific PDF by number (e.g., `1`, `33_1`, `34_2`).
6. **Optionally obfuscate** – use option `3` and choose obfuscation level 1–4.
7. **Deliver PDFs** – use generated files in `output/` for your authorized engagement.
8. **Monitor callbacks** – watch your listener for incoming DNS/HTTP/SMB requests.

## Observation
This tool is intended for **educational, research, and authorized penetration testing purposes only**. Generating, distributing, or delivering malicious PDF files to systems you do not own or have explicit written permission to test is illegal and unethical. The author assumes **no responsibility** for misuse, damage, or legal consequences resulting from the use of this tool. Always obtain proper authorization before conducting any security testing.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Hack%20pdf-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>