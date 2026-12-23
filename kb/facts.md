# Larkline support facts

**Owner** SohamDeshmukh

**Last reviewed** 2026-12-23

Meera last reviewed the [original facts sheet](../environment/facts/facts.md) on 2026-11-28. Each row retains its source and original fact owner. Paths beginning with `docs/` in the source column are relative to [environment](../environment/).

Use only [confirmed facts](#confirmed-facts) in customer replies. Apply the [19 review decisions](#review-decisions) when interpreting them. For the [9 unconfirmed claims](#unconfirmed-claims), follow the handling instructions below. Historical replies are evidence for review. They do not authorize a price, refund, exception or deadline.

## Review decisions

Dates on conversation links refer to the conversation in [the eligible set](../docs/v0/ingest-set.jsonl). Dates on document links refer to the stated update or archive date.

### Plans, credits and refunds

1. **Starter seats.** Starter includes two seats. A third user requires an upgrade. Use the plan table when the FAQ or an old reply gives a different count. [Plans, 2026-09-01](../environment/docs/plans-and-credits.md#L9) · [Team seats](../environment/docs/team-seats.md#L5) · [C-0122, 2026-08-07](../docs/v0/ingest-set.jsonl#L105)
2. **Credit rollover.** Unused plan credits expire at renewal. The balance resets to the plan allowance. Handle purchased top-up expiry separately. [Plans, 2026-09-01](../environment/docs/plans-and-credits.md#L28) · [C-0076, 2026-07-13](../docs/v0/ingest-set.jsonl#L70)
3. **Growth price.** Quote $129 per month for new Growth subscriptions from 2026-09-01. The $49 monthly price belongs to Starter. Exclude the duplicate-charge case from Growth pricing guidance. [Plans, 2026-09-01](../environment/docs/plans-and-credits.md#L7) · [C-0181, 2026-09-24](../docs/v0/ingest-set.jsonl#L158)
4. **Refund timing.** After Ops approval, allow 5 to 10 business days for the refund to appear on the card. Never promise a three-day turnaround. [Billing](../environment/docs/billing-and-invoices.md#L27) · [C-0162, 2026-09-09](../docs/v0/ingest-set.jsonl#L140) · [C-0187, 2026-09-30](../docs/v0/ingest-set.jsonl#L164) · [C-0292, 2026-11-24](../docs/v0/ingest-set.jsonl#L242)
5. **Refund authority.** Only Tara in Ops can approve a refund. Support may explain eligibility and refer the request to Tara. Never promise a refund. [Ops notes, 2026-08-19](../environment/docs/internal/ops-notes.md#L30) · [C-0162, 2026-09-09](../docs/v0/ingest-set.jsonl#L140) · [C-0187, 2026-09-30](../docs/v0/ingest-set.jsonl#L164)
6. **Monthly eligibility.** The standard policy covers only the first monthly charge, within 7 days and with fewer than 100 credits used. Send exceptions to Tara without promising approval. [Billing](../environment/docs/billing-and-invoices.md#L24) · [C-0187, 2026-09-30](../docs/v0/ingest-set.jsonl#L164)
7. **Free trial.** Trials starting on or after 2026-08-01 last 7 days. The 14-day duration applies only to earlier trials. [Trial, 2026-08-01](../environment/docs/trial.md#L3) · [Getting started, 2026-06-10](../environment/docs/getting-started.md#L7) · [C-0101, 2026-07-27](../docs/v0/ingest-set.jsonl#L89)
8. **Existing Growth subscriptions.** Customers who subscribed before 2026-09-01 keep $99 per month until their first renewal after 2026-12-01. Use $99 only for historical pricing and eligible existing customers. Verify the account, subscription date and renewal before quoting a customer-specific price. [Billing](../environment/docs/billing-and-invoices.md#L19) · [Archived prices, 2026-06-15](../environment/docs/old-pricing.md#L8) · [C-0244, 2026-10-30](../docs/v0/ingest-set.jsonl#L207)
9. **Monthly renewals.** Standard policy excludes renewal refunds. Tara may consider individual exceptions. Escalate requests without treating previous approvals as a guarantee. [Billing](../environment/docs/billing-and-invoices.md#L25) · [C-0083, 2026-07-15](../docs/v0/ingest-set.jsonl#L76) · [C-0287, 2026-11-21](../docs/v0/ingest-set.jsonl#L240)

### Ownership, billing issues and campaign support

10. **Ownership transfer.** Only the current Owner can transfer ownership through Settings > Team. If the Owner has left, ask Tara to verify the request manually. Never guarantee a transfer. [Team seats](../environment/docs/team-seats.md#L15) · [C-0041, 2026-06-24](../docs/v0/ingest-set.jsonl#L35) · [C-0045, 2026-06-25](../docs/v0/ingest-set.jsonl#L39) · [C-0241, 2026-10-28](../docs/v0/ingest-set.jsonl#L205)
11. **Deletion.** The Owner must request deletion. If the Owner has left, refer the request to Tara for verification. Do not promise deletion or assume the ownership transfer can be skipped. [Account and data](../environment/docs/account-and-data.md#L4) · [C-0059, 2026-07-03](../docs/v0/ingest-set.jsonl#L53)
12. **Email charges.** An email costs one credit. Check suspected double charges against account logs. Escalate confirmed defects to engineering without promising reimbursement. [C-0066, 2026-07-08](../docs/v0/ingest-set.jsonl#L63) · [C-0097, 2026-07-23](../docs/v0/ingest-set.jsonl#L86) · [C-0229, 2026-10-21](../docs/v0/ingest-set.jsonl#L196)
13. **CSV imports.** Excel CSV UTF-8 is supported. If the first header is missing or unreadable, check the file and import logs for a byte-order mark (BOM) issue. Escalate confirmed importer defects to engineering. [CSV import](../environment/docs/csv-import.md#L10) · [C-0015, 2026-06-08](../docs/v0/ingest-set.jsonl#L13) · [C-0207, 2026-10-13](../docs/v0/ingest-set.jsonl#L177) · [C-0225, 2026-10-20](../docs/v0/ingest-set.jsonl#L192)
14. **Replies and follow-ups.** An email or LinkedIn reply removes the lead from the sequence. Replies sync every 5 minutes. A follow-up can occasionally go out before the reply syncs, so avoid guaranteeing an immediate stop. [Sequences](../environment/docs/sequences.md#L15) · [C-0025, 2026-06-12](../docs/v0/ingest-set.jsonl#L22) · [C-0140, 2026-08-25](../docs/v0/ingest-set.jsonl#L123)
15. **Invoice downloads.** Direct the customer to Settings > Billing > Invoices to download the PDF. For persistent failures or a 404 error, verify the account details and logs. Escalate confirmed defects to engineering. [Billing](../environment/docs/billing-and-invoices.md#L5) · [C-0133, 2026-08-19](../docs/v0/ingest-set.jsonl#L116) · [C-0189, 2026-10-01](../docs/v0/ingest-set.jsonl#L166)

### Sender health and customer commitments

16. **Sender health.** Use the latest `sender health` entry for the relevant sender in `sender-worker.jsonl`. Treat `senders.status` as unreliable from 2026-10-01 until a fix is verified. The earlier lookup instructions predate that change. [Ops notes, 2026-08-19](../environment/docs/internal/ops-notes.md#L15) · [C-0194, 2026-10-05](../docs/v0/ingest-set.jsonl#L168) · [C-0215, 2026-10-16](../docs/v0/ingest-set.jsonl#L186) · [C-0264, 2026-11-10](../docs/v0/ingest-set.jsonl#L222) · [C-0297, 2026-11-26](../docs/v0/ingest-set.jsonl#L248)
17. **Unavailable sender.** A campaign may pause with `sender_unavailable` or stay `running` while sends are skipped. Verify campaign status and sender health in the logs. Reconnect the affected sender and press Resume only if the campaign is paused. [Senders](../environment/docs/senders.md#L30) · [C-0202, 2026-10-10](../docs/v0/ingest-set.jsonl#L174) · [C-0204, 2026-10-12](../docs/v0/ingest-set.jsonl#L176) · [C-0206, 2026-10-13](../docs/v0/ingest-set.jsonl#L178) · [C-0220, 2026-10-19](../docs/v0/ingest-set.jsonl#L188) · [C-0238, 2026-10-26](../docs/v0/ingest-set.jsonl#L203)
18. **Resolution dates.** Never guarantee a resolution date. Communicate verified progress. Share only authorized estimates and explain that the timing may change. [Ops notes, 2026-08-19](../environment/docs/internal/ops-notes.md#L30) · [C-0089, 2026-07-19](../docs/v0/ingest-set.jsonl#L80) · [C-0094, 2026-07-22](../docs/v0/ingest-set.jsonl#L84) · [C-0153, 2026-09-05](../docs/v0/ingest-set.jsonl#L133)
19. **LinkedIn reauthentication.** Treat `needs_reauth` as an expired LinkedIn session. Verify the sender type and latest health log before giving account-specific instructions. For a confirmed LinkedIn expiry, use Senders > Reconnect. [Sender status](../environment/docs/senders.md#L26) · [C-0125, 2026-08-13](../docs/v0/ingest-set.jsonl#L108) · [C-0277, 2026-11-18](../docs/v0/ingest-set.jsonl#L233)

## Confirmed facts

These 81 rows retain the original values. Apply the review decisions above for date limits, exceptions and account checks.

| key | value | status | source | owner |
|---|---|---|---|---|
| plan.starter.price | $49 per month | confirmed | docs/plans-and-credits.md | Tara |
| plan.growth.price | $129 per month (was $99 until 2026-09-01) | confirmed | docs/plans-and-credits.md | Tara |
| plan.agency.price | $349 per month | confirmed | docs/plans-and-credits.md | Tara |
| plan.annual_discount | Annual billing = 2 months free (pay for 10, get 12) | confirmed | docs/plans-and-credits.md | Tara |
| plan.growth.price_change_existing | Growth customers who subscribed before 2026-09-01 keep $99 until their renewal after 2026-12-01 | confirmed | docs/billing-and-invoices.md | Tara |
| plan.starter.seats | 2 seats included | confirmed | docs/plans-and-credits.md | Kabir |
| plan.growth.seats | 5 seats included | confirmed | docs/plans-and-credits.md | Kabir |
| plan.agency.seats | 15 seats included | confirmed | docs/plans-and-credits.md | Kabir |
| plan.extra_seat_price | $25 per extra seat per month, Growth and Agency only (Starter cannot add seats) | confirmed | docs/team-seats.md | Tara |
| plan.starter.credits | 1,000 credits per month | confirmed | docs/plans-and-credits.md | Kabir |
| plan.growth.credits | 5,000 credits per month | confirmed | docs/plans-and-credits.md | Kabir |
| plan.agency.credits | 20,000 credits per month | confirmed | docs/plans-and-credits.md | Kabir |
| plan.starter.senders_max | 2 senders | confirmed | docs/plans-and-credits.md | Kabir |
| plan.growth.senders_max | 10 senders | confirmed | docs/plans-and-credits.md | Kabir |
| plan.agency.senders_max | 50 senders | confirmed | docs/plans-and-credits.md | Kabir |
| plan.agency.client_workspaces | Agency can create up to 10 client workspaces under one bill | confirmed | docs/plans-and-credits.md | Kabir |
| plan.upgrade_timing | Upgrades apply immediately; you pay the prorated difference | confirmed | docs/billing-and-invoices.md | Tara |
| plan.downgrade_timing | Downgrades apply at the end of the current billing period | confirmed | docs/billing-and-invoices.md | Tara |
| plan.cancel | Cancel in Settings > Billing > Cancel plan; the plan stays active until the period ends | confirmed | docs/billing-and-invoices.md | Tara |
| credits.rollover | Unused credits do NOT roll over; the balance resets to the plan amount at renewal | confirmed | docs/plans-and-credits.md | Kabir |
| credits.topup_price | Top-up: $20 per 1,000 credits, any plan | confirmed | docs/plans-and-credits.md | Tara |
| credits.cost_email | 1 credit per email sent | confirmed | docs/plans-and-credits.md | Kabir |
| credits.cost_linkedin_invite | 2 credits per LinkedIn connection invite | confirmed | docs/plans-and-credits.md | Kabir |
| credits.cost_linkedin_message | 1 credit per LinkedIn message | confirmed | docs/plans-and-credits.md | Kabir |
| credits.cost_enrichment | 3 credits per email found by enrichment (nothing charged if not found) | confirmed | docs/plans-and-credits.md | Kabir |
| credits.zero_behaviour | At 0 credits every running campaign pauses with reason out_of_credits; it resumes after a top-up or renewal, but you must press Resume | confirmed | docs/campaign-statuses.md | Kabir |
| trial.length_days | 7 days (was 14 days until 2026-08-01) | confirmed | docs/trial.md | Tara |
| trial.credits | 200 credits during the trial | confirmed | docs/trial.md | Kabir |
| trial.card_required | No card needed to start the trial | confirmed | docs/trial.md | Tara |
| trial.extension | Ops can extend a trial once by 7 days, on request | confirmed | docs/trial.md | Tara |
| trial.end_behaviour | When the trial ends without a plan, the subscription becomes expired and campaigns pause with reason subscription_inactive | confirmed | docs/trial.md | Kabir |
| refund.monthly | First monthly charge is refundable within 7 days if fewer than 100 credits were used; later monthly charges are not refunded | confirmed | docs/billing-and-invoices.md | Tara |
| refund.annual | Annual plans: prorated refund if asked within 30 days of the charge | confirmed | docs/billing-and-invoices.md | Tara |
| refund.processing_time | Refunds take 5 to 10 business days to show on the card, after Ops approves | confirmed | docs/billing-and-invoices.md | Tara |
| refund.who_approves | Only Ops (Tara) approves refunds; support cannot promise one | confirmed | docs/internal/ops-notes.md | Tara |
| billing.invoice_location | Settings > Billing > Invoices, PDF download | confirmed | docs/billing-and-invoices.md | Tara |
| billing.tax_id | Add VAT or tax ID in Settings > Billing > Company details; it only appears on invoices issued after you add it | confirmed | docs/billing-and-invoices.md | Tara |
| billing.payment_methods | Visa, Mastercard, Amex. Bank transfer only for Agency annual | confirmed | docs/billing-and-invoices.md | Tara |
| billing.currency | Prices and charges are in USD only | confirmed | docs/billing-and-invoices.md | Tara |
| billing.failed_payment_grace | 3 days grace after a failed charge, then status past_due and campaigns pause with reason subscription_inactive | confirmed | docs/billing-and-invoices.md | Tara |
| senders.supported_mailboxes | Google Workspace and Microsoft 365 by OAuth, any other provider by SMTP + IMAP | confirmed | docs/senders.md | Kabir |
| senders.smtp_app_password | For Gmail or Outlook over SMTP with 2-step verification you need an app password, not your normal password | confirmed | docs/senders.md | Kabir |
| senders.status_values | connected, disconnected, rate_limited, needs_reauth | confirmed | docs/senders.md | Rohan |
| senders.linkedin_reauth | LinkedIn sessions expire about every 30 days or when you log in from a new device; fix with Senders > Reconnect | confirmed | docs/senders.md | Kabir |
| senders.password_change | Changing the mailbox password or revoking access disconnects the sender; reconnect it in Senders | confirmed | docs/senders.md | Kabir |
| limits.linkedin_invites_daily | Max 25 connection invites per LinkedIn sender per day | confirmed | docs/daily-limits.md | Kabir |
| limits.linkedin_invites_weekly | LinkedIn itself caps invites at about 100 per week; Larkline marks the sender rate_limited until the week resets | confirmed | docs/daily-limits.md | Kabir |
| limits.email_daily_max | Max 200 emails per mailbox per day | confirmed | docs/daily-limits.md | Kabir |
| limits.email_new_mailbox | New mailboxes: we recommend 30 per day for the first 2 weeks | confirmed | docs/deliverability.md | Kabir |
| limits.daily_limit_scope | A campaign's daily limit is per sender per day, not per campaign total | confirmed | docs/daily-limits.md | Kabir |
| limits.daily_limit_default | New campaigns start at 50 per sender per day; 0 means the campaign sends nothing | confirmed | docs/daily-limits.md | Kabir |
| hours.default | Working hours default to Mon to Fri, 09:00 to 17:00 | confirmed | docs/working-hours.md | Kabir |
| hours.timezone | Working hours use the campaign's own timezone setting, not the lead's and not your browser's | confirmed | docs/working-hours.md | Kabir |
| hours.overnight | A window cannot cross midnight (end must be after start) | confirmed | docs/working-hours.md | Rohan |
| campaign.status_values | draft, running, paused, ended | confirmed | docs/campaign-statuses.md | Kabir |
| campaign.pause_reasons | manual, out_of_credits, sender_unavailable, subscription_inactive, bounce_rate_high | confirmed | docs/campaign-statuses.md | Rohan |
| campaign.bounce_pause | A campaign auto-pauses when more than 8% of its last 100 emails bounced | confirmed | docs/campaign-statuses.md | Kabir |
| campaign.edit_running | You can edit steps of a running campaign; changes apply to leads that have not reached that step yet | confirmed | docs/sequences.md | Kabir |
| sequence.max_steps | 12 steps per sequence | confirmed | docs/sequences.md | Kabir |
| sequence.delay | Delays are in calendar days, minimum 1; a due step still waits for the next working-hours window | confirmed | docs/sequences.md | Kabir |
| sequence.stop_on_reply | A lead leaves the sequence when they reply by email or LinkedIn | confirmed | docs/sequences.md | Kabir |
| csv.max_rows | 10,000 rows per import | confirmed | docs/csv-import.md | Kabir |
| csv.max_size | 5 MB per file | confirmed | docs/csv-import.md | Kabir |
| csv.encoding | UTF-8 only; Excel "CSV UTF-8" works, "Unicode Text" (UTF-16) fails | confirmed | docs/csv-import.md | Rohan |
| csv.required_columns | Needs an email or linkedin_url column; first_name recommended | confirmed | docs/csv-import.md | Kabir |
| csv.duplicates | Leads already in the workspace (same email) are skipped | confirmed | docs/csv-import.md | Kabir |
| inbox.sync | Replies from all senders appear in Inbox; mailboxes sync every 5 minutes | confirmed | docs/replies-and-inbox.md | Kabir |
| integrations.webhook | CRM webhook posts JSON on reply_received, lead_interested, campaign_ended; 3 retries with backoff | confirmed | docs/integrations.md | Rohan |
| integrations.hubspot | Native HubSpot sync on Growth and Agency | confirmed | docs/integrations.md | Kabir |
| integrations.salesforce | No native Salesforce integration; use the webhook or Zapier | confirmed | docs/integrations.md | Kabir |
| integrations.zapier | Zapier works on all plans | confirmed | docs/integrations.md | Kabir |
| api.access | Public API on Growth and Agency | confirmed | docs/integrations.md | Rohan |
| team.roles | Owner, Admin, Member. Only Owner and Admin see billing | confirmed | docs/team-seats.md | Kabir |
| team.owner_transfer | Only the current Owner can transfer ownership (Settings > Team) | confirmed | docs/team-seats.md | Kabir |
| deliverability.open_tracking | Open tracking is on by default; we suggest turning it off for first cold emails | confirmed | docs/deliverability.md | Kabir |
| deliverability.custom_domain | Custom tracking domain via a CNAME to track.larkline.example | confirmed | docs/deliverability.md | Rohan |
| support.hours | Monday to Friday, 08:00 to 18:00 UTC | confirmed | docs/getting-started.md | Meera |
| support.first_response | First reply within 1 business day | confirmed | docs/getting-started.md | Meera |
| data.export | CSV export of leads and activity on every plan | confirmed | docs/account-and-data.md | Kabir |
| account.deletion | The Owner asks support; deletion is done within 30 days | confirmed | docs/account-and-data.md | Tara |
| linkedin.inmail | InMail is not supported | confirmed | docs/sequences.md | Kabir |

## Unconfirmed claims

These nine original claims remain `unconfirmed`. Keep their values out of customer replies. The source and owner identify where each claim came from and who can verify it.

| key | value | status | source | owner |
|---|---|---|---|---|
| credits.topup_expiry | Top-up credits stay valid for 90 days | unconfirmed | Slack thread 2026-08, Tara | Tara |
| billing.reissue_invoice | Ops can reissue a past invoice with new company details if it is from the current quarter | unconfirmed | Meera, email 2026-07 | Tara |
| hours.lead_timezone | Sending in each lead's own timezone is coming in Q1 2027 | unconfirmed | Kabir, call 2026-10 | Kabir |
| api.rate_limit | 60 requests per minute per API key | unconfirmed | Rohan, Slack 2026-09 | Rohan |
| support.agency_sla | 4 business hours first response for Agency | unconfirmed | sales deck, 2026-06 | Meera |
| data.retention_after_cancel | Workspace data is kept 90 days after cancellation, then deleted | unconfirmed | Kabir, Slack 2026-07 | Kabir |
| linkedin.salesnav_import | Sales Navigator search import, up to 2,500 leads per search | unconfirmed | Kabir, call 2026-08 | Kabir |
| agency.white_label | White-label client portal on Agency | unconfirmed | sales deck, 2026-06 | Kabir |
| referral.discount | Referred customers get 20% off their first 3 months | unconfirmed | Meera, Slack 2026-06 | Tara |

### How to handle these questions

1. **Top-up expiry** (`credits.topup_expiry`). Refer expiry questions to Tara. Do not quote a validity period or infer one from the monthly reset of plan credits.
2. **Invoice reissue** (`billing.reissue_invoice`). Tara decides each request individually. Escalate without promising reissue or applying a current-quarter eligibility rule. [C-0093, 2026-07-21](../docs/v0/ingest-set.jsonl#L83) · [C-0175, 2026-09-18](../docs/v0/ingest-set.jsonl#L151) · [C-0278, 2026-11-18](../docs/v0/ingest-set.jsonl#L234)
3. **Lead timezone** (`hours.lead_timezone`). Explain that working hours use the campaign timezone. Recommend separate campaigns by region, each with its own timezone. Do not promise a launch date for per-lead scheduling. [Working hours](../environment/docs/working-hours.md#L12) · [C-0044, 2026-06-25](../docs/v0/ingest-set.jsonl#L37) · [C-0199, 2026-10-08](../docs/v0/ingest-set.jsonl#L172)
4. **API rate limit** (`api.rate_limit`). Explain that Growth and Agency include public API access. Refer rate-limit questions to Rohan without quoting a request limit. [Integrations](../environment/docs/integrations.md#L26)
5. **Agency response time** (`support.agency_sla`). Give the general first-response time of one business day. Refer Agency-specific service commitments to Meera. [Getting started, 2026-06-10](../environment/docs/getting-started.md#L25)
6. **Data after cancellation** (`data.retention_after_cancel`). Explain that the plan remains active through the paid period. Recommend exporting leads and activity before cancelling. Refer retention questions to Kabir without promising a retention period. [Billing](../environment/docs/billing-and-invoices.md#L10) · [C-0159, 2026-09-08](../docs/v0/ingest-set.jsonl#L139)
7. **Sales Navigator** (`linkedin.salesnav_import`). Leave both direct import and the per-search limit unconfirmed. Explain the supported CSV import method and refer Sales Navigator questions to Kabir. [CSV import](../environment/docs/csv-import.md#L3)
8. **White-label portal** (`agency.white_label`). Explain that Agency supports up to 10 client workspaces under one bill. Refer branding and white-label questions to Kabir without promising a portal. [Plans, 2026-09-01](../environment/docs/plans-and-credits.md#L12) · [C-0281, 2026-11-19](../docs/v0/ingest-set.jsonl#L235)
9. **Referral discount** (`referral.discount`). Never promise or apply a referral discount. Explain the confirmed annual offer when relevant (pay for 10 months and get 12). Send referral requests to Tara. [Plans, 2026-09-01](../environment/docs/plans-and-credits.md#L15) · [C-0007, 2026-06-02](../docs/v0/ingest-set.jsonl#L6) · [C-0019, 2026-06-09](../docs/v0/ingest-set.jsonl#L17) · [C-0046, 2026-06-25](../docs/v0/ingest-set.jsonl#L40) · [C-0182, 2026-09-25](../docs/v0/ingest-set.jsonl#L159)
