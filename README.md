<h1 align="center">WISE Spam · Outlook add-on for Proxmox Mail Gateway</h1>
<p align="center"><strong>Full management of your personal PMG spam quarantine in classic Outlook for Windows.</strong></p>
<p align="center">
  <a href="https://github.com/dzikypl/WISE-spam/releases/latest/download/Setup.exe"><img src="download.svg" width="300" alt="Download the latest WISE Spam Setup.exe for Windows"></a><br>
  <a href="https://github.com/dzikypl/WISE-spam/releases/latest"><img src="https://img.shields.io/github/v/release/dzikypl/WISE-spam?style=flat-square&amp;label=Version&amp;color=0369a1" alt="Latest version"></a>
  <img src="https://img.shields.io/github/downloads/dzikypl/WISE-spam/Setup.exe?displayAssetName=false&amp;style=flat-square&amp;label=Setup%20downloads&amp;color=14823b" alt="Setup downloads"><br>
  <sub>Latest Windows installer · 32-bit and 64-bit Outlook · .NET and VSTO included</sub>
</p>
<p align="center">Built for <a href="https://www.wise-group.com/">WISE Group</a> customers. Free for everyone, for personal and commercial use.<br><strong>No resale or rebranding.</strong> Please respect our code and the work behind it. The <a href="LICENSE">freeware license</a> prohibits unauthorized modification and reuse of protected code.<br><sub>Want to offer WISE Spam to your customers? <a href="#want-a-white-label-edition">See how</a>.</sub></p>

## Sign in with a PMG link or LDAP

Use a **quarantine report link** or **LDAP authentication** with your username and password, depending on your gateway configuration. You can connect to your own PMG without a WISE account.

> [!IMPORTANT]
> **Single sign-on (SSO) is in development.** If your organization needs SSO, [contact WISE Group about SSO](mailto:hello@wise-group.com?subject=WISE%20Spam%20SSO).

<p align="center">
  <a href="#installation">Installation &amp; MSI options</a> ·
  <a href="CONNECT.md">Connection guide</a> ·
  <a href="#abuse-and-unsubscribe">New in 1.0.11 · Abuse &amp; Unsubscribe</a>
</p>

## Inside Outlook

The **WISE Spam** group on the Outlook ribbon lets you open **Quarantine**, **Block** or **Trust** without leaving your inbox. Compact view hides **Block** and **Trust**. The ribbon and context menu below show Outlook in Polish.

![Classic Outlook ribbon showing Quarantine, Block, Trust, Abuse and Unsubscribe in the WISE Spam group](outlook-ribbon.png)

Right-click a message and open **WISE Spam** to block or trust the sender or the entire domain. These commands remain available in compact mode.

![Outlook context menu with the expanded WISE Spam submenu](outlook-menu.png)

## Abuse and Unsubscribe

Select one received email in classic Outlook or open it in a separate window. **Abuse** and **Unsubscribe** appear independently when the message headers provide the corresponding contact or link. Both work in **compact and expanded view**, even before you connect to PMG.

### Abuse · Report spam to the provider

Choose **Abuse** to report a message without blocking the sender or moving the email. Check the reporting address, select one recipient if several are listed, then choose **Open draft**.

![Abuse dialog showing the reporting address, attachment warning and Open draft button](abuse-en.png)

Outlook opens an editable report in English with the original email and `headers.txt` attached. **Verify the recipient independently before you send.** The address comes from the message and can be forged. Check that you can share the entire email, including its attachments.

### Unsubscribe · Leave a mailing list

Choose **Unsubscribe** on a newsletter you recognize. If its `List-Unsubscribe` header offers both methods, choose how to leave the list.

![Unsubscribe dialog with a choice between an email request and the mailing list website](unsubscribe-en.png)

- **Open draft** prepares an editable email without attachments. Check the sending account and send it from Outlook.
- **Open in browser** opens the displayed web address. Check the domain and full link before continuing. The site may ask you to confirm.

Selecting a message never sends a report or opens a link. For suspicious mail, avoid unsubscribing. Following a link or sending a request can confirm that your address is active.

## Manage your Proxmox Mail Gateway quarantine

![WISE Spam showing two mailbox tabs, quarantine search and delivery controls](main-en.png)

## Review mail and manage senders

- **Find a missing message.** Search by subject or sender, change the date range, preview the message and deliver it to your inbox or delete it.
- **Switch between quarantines.** Connect several PMG servers or link multiple quarantines to a single Outlook mailbox. Tabs with new messages move to the front.
- **Block or trust a sender.** Right-click a message in Outlook or use the WISE Spam ribbon. Choose an address or an entire domain and review conflicts before saving.
- **Choose when to refresh.** Set an automatic refresh interval, switch to a compact ribbon or change the interface language in Settings.

### Mark a message as spam

Select a message in Outlook, choose **Block**, then select **Email addresses** or **Domains**. Check the target accounts and leave **Move the message to Junk Email** selected if you want to move the original message. If a reporting address is available, you can also select **Draft a spam report to the provider in Outlook**. This option is off by default. Click **Confirm** to save the rule.

![Block dialog with the optional spam report, reporting address and Move to Junk Email checkbox](confirm-en.png)

WISE Spam excludes reporting addresses from **Block** and **Trust** suggestions. It recognizes `X-Report-Abuse`, `X-Report-Spam`, `X-Abuse-Contact`, `X-Complaints-To` and `Complaints-To`. Closing the draft leaves saved rules in place.

**Check the selected accounts before confirming.** By default, all configured quarantines are selected for rule changes. In quarantine, a successful **Block** also deletes the original message and **Trust** delivers it. The message action runs only once, in the source quarantine.

## Security & privacy

**WISE Spam connects directly to the Proxmox Mail Gateway you configure.** There is no WISE intermediary, analytics service or license server in the connection. When you use your own PMG, WISE Group does not receive your sign-in details or quarantine traffic.

```text
Classic Outlook  ⇄  WISE Spam on your PC  ⇄  HTTPS  ⇄  Your PMG server
```

- **Server choice.** New connections start with `https://mta.wise-group.com`, the gateway for WISE customers. If you use another provider, enter its verified HTTPS address before requesting a link or signing in. The add-in does not automatically follow HTTP redirects.
- **Data in transit.** Sign-in details, link requests, quarantine queries and actions go to the selected PMG. If you apply a rule to multiple accounts, each selected gateway receives the relevant address or domain.
- **On your PC.** Windows Credential Manager stores saved access credentials. Connection settings and recent message IDs for notifications are stored under `%LOCALAPPDATA%\WISE\Spam`.
- **Link detection.** While waiting for a requested link, the add-in checks new arrivals in the selected Inbox for up to three minutes. It does not scan your mailbox history. You can also select a report or paste a link yourself.
- **Reports and unsubscribe requests.** WISE Spam checks the selected email’s headers locally. When you request a report from quarantine, it retrieves the original email from your PMG. Sending a draft shares its contents with the recipient you choose. Opening an unsubscribe link connects your browser to the listed website.
- **External links.** Clicking the WISE logo or website link opens the WISE Group site in your browser. This is optional and separate from quarantine access.

To report a security concern privately, email [support@wise-group.com](mailto:support@wise-group.com?subject=WISE%20Spam%20security). Omit passwords, access links and message contents.

## Installation

Use **classic Outlook for Windows**. Quarantine management requires a PMG account with HTTPS access. [New Outlook does not support VSTO add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/one-outlook).

### Recommended · All-in-one Setup

1. Download [**Setup.exe**](https://github.com/dzikypl/WISE-spam/releases/latest/download/Setup.exe) and [verify it](#verify-the-installer). This single file includes both MSI packages, **.NET Framework 4.8** and the **Microsoft Visual Studio Tools for Office Runtime (VSTO)**.
2. Close Outlook, run Setup and choose **Install**. Setup checks the Office architecture, installs missing prerequisites and selects the matching add-in. You may need administrator approval for Microsoft components or a restart.
3. Restart Outlook and select **WISE Spam → Quarantine → Settings → + Add quarantine**.

### Standalone MSI · For managed deployments

If both prerequisites are already installed, you can use one of the smaller [MSI packages](https://github.com/dzikypl/WISE-spam/releases/tag/v1.0.11). Check **File → Office Account → About Outlook** (Outlook 2010 · **File → Help**). Choose **x86** for 32-bit Outlook or **x64** for 64-bit Outlook, regardless of Windows bitness. Verify the file and close Outlook before installing. Choose either Setup or one MSI.

> [!WARNING]
> **Self-signed certificates.** WISE manages trust within its own domain. Outside it, Windows or Office may warn about an untrusted publisher. Setup has a separate test certificate and may require approval even on managed devices. Only allow the specific verified file if permitted by your IT policy. Do not disable Windows or Office security checks.

## Connect with a PMG link

Confirm your gateway address with your mail administrator. If you use another provider, **replace the default WISE server before entering a link or password**.

Select your Outlook mailbox, enter your PMG email address and choose **PMG report link**. Leave **Access link** empty and click **Request link**. Keep Outlook open for up to three minutes while WISE Spam receives the email and connects.

[**See all three ways to connect, renew access and troubleshoot missing emails →**](CONNECT.md)

![Add quarantine dialog with Request link, Get link from selected report and Access link](login-en.png)

## Connect with LDAP

Choose **LDAP username and password** if enabled by your PMG administrator. Verify the server address, enter your credentials and click **Connect and save**.

![Outlook add-in settings for PMG accounts, language and automatic refresh](settings-en.png)

## Verify the installer

From the download folder, run the following in PowerShell. For MSI, substitute your downloaded filename.

```powershell
$file = '.\Setup.exe'
Get-FileHash $file -Algorithm SHA256
$signature = Get-AuthenticodeSignature $file
$signature | Format-List Status, StatusMessage
$signature.SignerCertificate | Format-List Subject, Thumbprint
```

| File | SHA-256 reference | Publisher and certificate thumbprint |
| --- | --- | --- |
| Setup.exe | [Setup-SHA256.txt](https://github.com/dzikypl/WISE-spam/releases/download/v1.0.11/Setup-SHA256.txt) | WISE Spam Setup TEST · `713CF5ABC74860276F5ACB946062E71391092025` |
| x86 or x64 MSI | [SHA256SUMS.txt](https://github.com/dzikypl/WISE-spam/releases/download/v1.0.11/SHA256SUMS.txt) | WISE Spam TEST · `E4BDBE0CFC56577975F4D989B2B3D3B805910CB4` |

Compare the file hash with the corresponding reference in [release assets](https://github.com/dzikypl/WISE-spam/releases/tag/v1.0.11). A self-signed certificate can produce an untrusted-root warning. Stop if the signature is missing, the hash or thumbprint differs, or another validation error appears. Confirm fingerprints independently with WISE Group before trusting any publisher.

## Want a white-label edition?

> [!IMPORTANT]
> **Offer WISE Spam to your customers under your own brand.** We can replace the WISE logo with yours and prepare a custom installer preconfigured for your organization. For example, we can set your Proxmox Mail Gateway address in advance so customers can sign in without entering the server address themselves.
>
> ![White-label preview of the Outlook add-in window header with Custom Logo and two example mailboxes](custom-logo.png)
>
> [Contact WISE Group about a white-label installer](mailto:hello@wise-group.com?subject=WISE%20Spam%20white-label%20installer) to discuss your branding, configuration and distribution rights. White-label editions require a separate agreement.

## License and support

[WISE Freeware License 1.0](LICENSE) permits free personal and commercial use, including internal deployment. This is a binary distribution. Modification, resale and distribution of modified versions are prohibited subject to the exceptions in the license.

[Report a problem](https://github.com/dzikypl/WISE-spam/issues) with your Outlook version, bitness and steps to reproduce it. **Keep quarantine links, passwords and private email out of public issues.**

If WISE Spam helps you, you can support development on Ko-fi.

<a href="https://ko-fi.com/dziky"><img height="36" src="https://storage.ko-fi.com/cdn/kofi6.png?v=6" alt="Buy me a coffee on Ko-fi"></a>

<details>
<summary>Product name and search terms</summary>

If you searched for “outlook add-on for proxmox mail gasteway”, the correct product name is **Proxmox Mail Gateway (PMG)**. WISE Spam is a third-party Microsoft Outlook add-in for managing your personal spam quarantine.

</details>
