<h1 align="center">WISE Spam for Outlook</h1>
<p align="center"><strong>Manage your Proxmox Mail Gateway quarantine in classic Outlook for Windows.</strong></p>
<p align="center">Built for <a href="https://www.wise-group.com/">WISE Group</a> customers. Free for everyone, including businesses.<br>Use your own PMG server. No WISE subscription required.</p>

<p align="center">
  <a href="https://github.com/dzikypl/WISE-spam/releases/latest"><strong>Download for Windows</strong></a> ·
  <a href="#installation">Installation</a> ·
  <a href="CONNECT.md">Connect with a PMG link</a> ·
  <a href="LICENSE">Freeware license</a>
</p>

## Want a white-label edition?

> [!IMPORTANT]
> **Offer WISE Spam under your own brand.** Hosting providers, MSPs and IT teams can [contact WISE Group at hello@wise-group.com](mailto:hello@wise-group.com?subject=WISE%20Spam%20white-label%20edition) to discuss branding and distribution rights. White-label editions require a separate agreement.

![WISE Spam showing two mailbox tabs, quarantine search and delivery controls](main-en.png)

## Review mail and manage senders

- **Find a missing message.** Search by subject or sender, change the date range, preview the message and deliver it to your inbox or delete it.
- **Switch between quarantines.** Connect several PMG servers or link multiple quarantines to a single Outlook mailbox. Tabs with new messages move to the front.
- **Block or trust a sender.** Right-click a message in Outlook or use the WISE Spam ribbon. Choose an address or an entire domain and review conflicts before saving.
- **Choose when to refresh.** Set an automatic refresh interval, switch to a compact ribbon or change the interface language in Settings.

| Choose addresses and target accounts | Manage connections and preferences |
| --- | --- |
| [![Block a sender across selected PMG accounts](confirm-en.png)](confirm-en.png) | [![Settings for language, connections and refresh interval](settings-en.png)](settings-en.png) |

**Check the selected accounts before confirming.** By default, all configured quarantines are selected for rule changes. In quarantine, a successful **Block** also deletes the original message and **Trust** delivers it. The message action runs only once, in the source quarantine.

## Security & privacy

**WISE Spam connects directly to the Proxmox Mail Gateway you configure.** There is no WISE intermediary, analytics service or license server in the connection. When you use your own PMG, the add-in sends no quarantine data or credentials to WISE Group.

```text
Classic Outlook  ⇄  WISE Spam on your PC  ⇄  HTTPS  ⇄  Your PMG server
```

- **Server choice.** New connections start with `https://mta.wise-group.com`, the gateway for WISE customers. If you use another provider, enter its verified HTTPS address before requesting a link or signing in. The add-in does not automatically follow HTTP redirects.
- **Data in transit.** Sign-in details, link requests, quarantine queries and actions go to the selected PMG. If you apply a rule to multiple accounts, each selected gateway receives the relevant address or domain.
- **On your PC.** Windows Credential Manager stores saved access credentials. Connection settings and recent message IDs for notifications are stored under `%LOCALAPPDATA%\WISE\Spam`.
- **Link detection.** While waiting for a requested link, the add-in checks new arrivals in the selected Inbox for up to three minutes. It does not scan your mailbox history. You can also select a report or paste a link yourself.
- **External links.** Clicking the WISE logo or website link opens the WISE Group site in your browser. This is optional and separate from quarantine access.

To report a security concern privately, email [support@wise-group.com](mailto:support@wise-group.com?subject=WISE%20Spam%20security). Omit passwords, access links and message contents.

## Installation

You need **classic Outlook for Windows**, .NET Framework 4.8 or later in the 4.x family, the [VSTO Runtime](https://learn.microsoft.com/en-us/visualstudio/vsto/visual-studio-tools-for-office-runtime) and access to a PMG quarantine over HTTPS. [New Outlook does not support VSTO add-ins](https://learn.microsoft.com/en-us/office/dev/add-ins/outlook/one-outlook).

> [!WARNING]
> **Self-signed publisher.** WISE Group manages trust inside its own domain. Outside that domain, Windows or Office may report an unknown or untrusted publisher. Version 1.0.10 is signed by **WISE Spam TEST**. Verify the files below before allowing this specific installer or publisher. If policy blocks it, ask your IT administrator. Keep Windows and Office security checks enabled.

1. In Outlook, open **File → Office Account → About Outlook**. Choose the installer that matches **Outlook's** bitness, even if Windows is 64-bit.
2. Open [GitHub Releases](https://github.com/dzikypl/WISE-spam/releases/latest). Under **Assets**, download the **x64.msi** for 64-bit Outlook or **x86.msi** for 32-bit Outlook, plus **SHA256SUMS.txt**.
3. [Verify the installer](#verify-the-installer), close Outlook and run the MSI for your Windows account.
4. Restart Outlook and select **WISE Spam → Quarantine → Settings → + Add quarantine**.

## Connect with a PMG link

Confirm your gateway address with your mail administrator. If you use another provider, **replace the default WISE server before entering a link or password**.

Select your Outlook mailbox, enter your PMG email address and choose **PMG report link**. Leave **Access link** empty and click **Request link**. Keep Outlook open for up to three minutes while WISE Spam receives the email and connects.

[**See all three ways to connect, renew access and troubleshoot missing emails →**](CONNECT.md)

![Add quarantine dialog with Request link, Get link from selected report and Access link](login-en.png)

## Verify the installer

In PowerShell, open the download folder and run these commands. Replace `x64` with `x86` for 32-bit Outlook.

```powershell
$file = '.\WiseSpam-1.0.10-x64.msi'
Get-FileHash $file -Algorithm SHA256
$signature = Get-AuthenticodeSignature $file
$signature | Format-List Status, StatusMessage
$signature.SignerCertificate | Format-List Subject, Thumbprint
```

Compare the file hash with **SHA256SUMS.txt**. The signing certificate thumbprint for **1.0.10** is `5A5C6F4B5FB24BB64D7877EC9EC8305B6BC452BD`. A self-signed certificate can produce an untrusted-root warning. Stop if the signature is missing, the hash or thumbprint differs, or another validation error appears.

The optional `.cer` asset contains the public certificate. A checksum from the same download location alone cannot establish publisher identity. Confirm the fingerprint independently with [WISE Group](https://www.wise-group.com/) before trusting the publisher.

## License and support

[WISE Freeware License 1.0](LICENSE) permits free personal and commercial use, including internal deployment. This is a binary distribution. Modification, resale and distribution of modified versions are prohibited subject to the exceptions in the license.

[Report a problem](https://github.com/dzikypl/WISE-spam/issues) with your Outlook version, bitness and steps to reproduce it. **Keep quarantine links, passwords and private email out of public issues.**

If WISE Spam helps you, you can support development on Ko-fi.

<a href="https://ko-fi.com/dziky"><img height="36" src="https://storage.ko-fi.com/cdn/kofi6.png?v=6" alt="Buy me a coffee on Ko-fi"></a>
