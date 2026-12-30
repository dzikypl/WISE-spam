# Connect Outlook to your PMG quarantine

[← Installation and downloads](README.md#installation)

You can connect using a quarantine link without entering your mailbox password. Ask your mail administrator for your **HTTPS gateway address and port** first.

> [!CAUTION]
> A quarantine link grants access to your mail. Treat it like a password. Never post it in an issue, forward it to support or include it in a screenshot.

## 1. Choose your mailbox

If you already have a spam report, select the latest one in Outlook first. Open **WISE Spam → Quarantine → Settings** and click **+ Add quarantine**.

![PMG connections in Settings with the Add quarantine button at the top right](settings-en.png)

## 2. Check the connection details

| Field | What to enter |
| --- | --- |
| **Outlook mailbox** | Select the mailbox that receives your PMG messages. |
| **PMG login** | Enter the email address whose quarantine you want to open. It can differ from the Outlook address. |
| **PMG server address** | WISE customers can use `https://mta.wise-group.com` if confirmed by their administrator. For other servers, replace it with your own address, for example `https://pmg.example.org:8006`. Omit paths and link parameters. |
| **Sign-in method** | Select **PMG report link**. |

![The Add quarantine dialog with the three ways to supply a quarantine link](login-en.png)

## 3. Choose one way to supply the link

### A. Request a new link automatically

1. Leave **Access link** blank. Confirm the server and destination email, then click **Request link** once.
2. Leave Outlook and the dialog open for up to **three minutes**. The email must arrive in the selected mailbox's **Inbox**. The add-in watches new mail only.
3. WISE Spam checks the server, port and account, then opens the quarantine. After saving the connection it marks the link email as read. Click **OK** when the connection is confirmed.

Your PMG administrator must enable self-service links. PMG can limit requests to **one per address per hour**. If the email arrives late, use method C instead of requesting another one.

### B. Use a report already in Outlook

Select the latest PMG spam report for this mailbox before opening the dialog. Click **Get link from selected report**, check that **Access link** is populated, then choose **Connect and save**.

### C. Paste a link manually

Open your own PMG report or link email. Copy the full **quarantine management link**. Avoid links that deliver or delete an individual message. Paste the complete URL into **Access link** and click **Connect and save**. The server and port must match the verified gateway.

## 4. Check the result

Open **Quarantine**, select the correct mailbox tab and compare the last seven days with PMG. An empty list can simply mean no mail was quarantined. Repeat the setup to connect another mailbox or server.

![Quarantine tabs and the Last 7 days filter](main-en.png)

## If the connection fails

| Symptom | Next step |
| --- | --- |
| The email arrived but the dialog is still waiting | Check whether a rule moved it, it arrived in another mailbox or the subject was customized. Use method C. |
| No email arrived | Verify the PMG login, self-service availability and request limit with your administrator. |
| The link expired | Use **Reconnect** or **Settings → Edit connection**, then request a new link or paste one from a newer report. |
| The server or account differs | Stop and confirm the gateway, port and account with your administrator before accepting a new mapping. |
| Your organization uses LDAP | If enabled by your administrator, choose **LDAP username and password** and then **Connect and save**. |

The add-in stores access credentials in **Windows Credential Manager**. To remove a local connection, use **Settings → Remove connection**. Your PMG quarantine and sender lists remain on the server.
