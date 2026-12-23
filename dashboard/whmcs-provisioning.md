# WHMCS provisioning

If you sell Morpheus servers through **WHMCS**, the Morpheus module creates each customer in the dashboard automatically when an order is activated. Each WHMCS service gets:

- a customer account (signs in with the customer's e-mail);
- a license;
- a server.

You don't have to create users, licenses or servers by hand.

{% hint style="info" %}
The license key never goes through WHMCS. Only administrators see it, in the dashboard. Customers install the agent with a **one-time install command**, and the installer writes the license on their machine by itself.
{% endhint %}

## What each WHMCS action does

| WHMCS | Morpheus dashboard |
|---|---|
| Create | Creates the customer account, license and server, plus an install command that works once and expires in 7 days. A retry never creates duplicates. |
| Suspend | The license is suspended. The panel turns read-only for that server, and the game servers stop at their next license check. |
| Unsuspend | The license is active again. A license revoked by an administrator in the dashboard stays revoked. |
| Terminate | Revokes and deletes the license and the server. The customer account is removed only if WHMCS created it and nothing else is left. |
| Change password | Changes the customer's panel password. |
| Login (SSO) | **Open Morpheus panel** signs the customer in directly with a one-time link that is valid for 60 seconds. |
| New install command | Available to the admin and in the client area. Any unused previous command stops working. |

## Customer experience

1. The customer orders the product in WHMCS.
2. The welcome e-mail and the client area show the install command, for example:

   ```powershell
   irm "https://api.muonlinemobile.com/agent/setup.ps1?t=…" | iex
   ```

3. On the Windows VPS that runs the MuServer, the customer opens **PowerShell as Administrator** and pastes the command.
4. The installer asks only for the MuServer folder and the CDN FTP details.
5. The agent connects and the server shows up as **online**. The server identity is written automatically on this first connection.

If the command has already been used or has expired, the installer says so. The customer can generate a new one in the client area.

## Setting it up

The setup is done by whoever runs the dashboard (VPS `.env`) and WHMCS:

1. **Turn on the provisioning API.** In the VPS `.env`, set `BILLING_API_KEY` (32+ characters, for example `openssl rand -hex 32`). Optionally set `BILLING_ALLOWED_IPS` to the WHMCS public IP. Then restart the API.
2. **Install the module.** Copy `integrations/whmcs/modules/servers/morpheus` into WHMCS `modules/servers/`.
3. **Add a server in WHMCS** with module **Morpheus Emulator**, hostname `api.muonlinemobile.com`, and the key in the **Password** field. Use **Test Connection** to check it.
4. **Create a product** of type “Other” that uses the module, and set it to provision automatically on payment.

The full step-by-step guide, including the welcome e-mail template, is in `integrations/whmcs/README.md` in the repository.
