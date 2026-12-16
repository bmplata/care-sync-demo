# CareSync-AU-demo

An interactive, role-based web application prototype built for Australian NDIS service providers supporting **NDIA-Managed**, **Plan-Managed**, and **Self-Managed** participants.

## Key Features
- **Client / Participant Portal (Mobile View):** View staggered annual & quarterly NDIS budgets, submit support requests with hour steppers, and manage upcoming shifts with 7-clear-day NDIS short-notice cancellation rules.
- **Service Worker App (Mobile View):** Accept or decline offered shifts (with decline reason routing), clock in/out with a live shift timer, log provider/client travel kilometers, and preview weekly **SCHADS Award** gross earnings.
- **Admin Command Center (Desktop View):**
  - **Location Dispatch:** Match pending requests with nearby available workers while enforcing NDIS Worker Screening clearance checks.
  - **Automated Billing & NDIA Bulk CSV:** Export `myplace`-compliant bulk claim CSVs (`<= 20` characters filename, `P2` GST-free codes) and preview/send NDIS tax invoices.
  - **SCHADS Payroll & Margins:** Export Xero/MYOB-ready payroll summaries with real-time shift gross margin tracking.
  - **Staggered Budget Reports:** Track quarterly burn rates across all participants.
- **White-Label Branding:** Click **Edit Brand** in the top header to customize the company name, ABN, and NDIS Registration Number.

## How to Host `CareSync-AU-demo` on GitHub Pages
1. Create a new repository on GitHub named **`CareSync-AU-demo`**.
2. Upload **`index.html`** and **`README.md`** to the root of the repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**.
5. Choose **`main`** and **`/ (root)`**, then click **Save**.
6. Your clean, unbranded link will be live at `https://<your-github-username>.github.io/CareSync-AU-demo/`.