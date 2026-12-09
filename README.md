# Email tools for Magento 2

Metapackage that installs the email suite: a log of every email the store sends, a guard that keeps the mail of a test or staging store away from real people, and a test email with checks of the mail settings. Mail still goes out through Magento's own mail transport, with the SMTP settings the store already has.

```bash
composer require hryvinskyi/magento2-email-pack
bin/magento setup:upgrade
bin/magento setup:di:compile  # production mode only
bin/magento setup:static-content:deploy -f  # production mode only
bin/magento cache:flush
```

Run from the Magento root, with Magento Open Source or Adobe Commerce 2.4.8 or later and PHP 8.3 to 8.5 with the `intl` and `sodium` extensions. Magento refuses to enable a module while one it requires is disabled, so on a store that disabled modules by hand enable the suite's modules together: `bin/magento module:enable Hryvinskyi_Base Hryvinskyi_AdminUi Hryvinskyi_ConfigurationFields Hryvinskyi_ActivityLog Hryvinskyi_Clock Hryvinskyi_EmailTransport Hryvinskyi_EmailLogger Hryvinskyi_EmailGuard Hryvinskyi_EmailDiagnostics`, before `setup:upgrade`.

A store that runs `hryvinskyi/magento2-module-email-logger` 1.x moves to 2.0 with the pack. Read [Upgrading from 1.x](https://github.com/hryvinskyi/magento2-module-email-logger#upgrading-from-1x) first: the grid, the permissions and the settings move, and `setup:upgrade` converts the emails already logged.

It installs:

- `hryvinskyi/magento2-module-email-logger`, the log: each email with its recipients, content, attachments and outcome, under **System › Activity Log › Emails**, with resend from the email's page. The emails are activities of `hryvinskyi/magento2-activity-log`, which the pack installs too.
- `hryvinskyi/magento2-email-guard`, the guard: sends every mail to addresses of your own, or only to the recipients you allow.
- `hryvinskyi/magento2-email-diagnostics`, the test email and the checks of the settings that most often stop mail.
- `hryvinskyi/magento2-email-transport`, the shared block the three build on: it reads a mail and carries the notes of one module about a mail to another. It has no settings.

`hryvinskyi/magento2-email-logger-gdpr` is not in the pack. Install it on a store that runs `hryvinskyi/magento2-gdpr`: it adds the logged emails to the data-subject requests.

After the install no email is logged and no mail is guarded. The Activity Log itself records from the start: **Stores › Configuration › Hryvinskyi Extensions › Activity Log › Record Activity** is **Yes** by default. To bring a store into use:

1. Open **Stores › Configuration › Advanced › System › Email Diagnostics**, send a test email and run the checks.
2. Open **Stores › Configuration › Hryvinskyi Extensions › Email Log** and set **Log Emails** to **Yes**. Saved content holds secrets such as password-reset links, so decide who may read it, and how long emails are kept, before you turn it on. Emails are recorded only while **Record Activity** is **Yes**.
3. Give each admin role the permissions it needs under **System › Permissions › User Roles**: **System › Activity Log › Email Logs** for the log, and **Email Log Settings**, **Email Guard Settings** and **Email Diagnostics** under **Stores › Settings › Configuration**.
4. On every test or staging environment, lock the guard in `app/etc/env.php`, so a database copied from production does not turn it off:

   ```bash
   bin/magento config:set email_guard/general/mode redirect --lock-env
   bin/magento config:set email_guard/general/redirect_to <your_team_mailbox> --lock-env
   ```

   Then send a test email again: the answer says that it was not handed over for the address you typed, and it arrives in your mailbox.

Each package's README describes its settings, permissions and limits.
