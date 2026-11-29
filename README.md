# Real Estate Rental Marketplace: Working Model

A small, browser-based model of the Real Estate Rental Marketplace from the DBMS PBL report (CSL0311). It runs entirely in the browser with no server or installation.

## Live demo

Deploy with GitHub Pages (see below). The live link is: https://dubeyprahlad437-arch.github.io/real.estate./

## What it demonstrates

| Report topic | How the model shows it |
|---|---|
| Rental price snapshot (4.1) | Approving an application creates a lease that freezes rent, deposit and maintenance. Changing the advertised rent later does not change the lease. |
| Availability and status timeline (4.2, 4.4) | Each application keeps a history: Submitted, then Approved or Rejected. |
| Business rules (5.2) | Only owners publish listings. Unavailable properties cannot get new applications. Approval is blocked for a leased property. Negative amounts are rejected. Reviews need an active or completed lease. A tenant can review a property only once. |
| Payments and deposits (9, 10) | Rent and deposit payments require an active lease. The deposit is marked as paid on the lease. |
| Lease lifecycle | Owners mark a lease as completed, which makes the property available again. |
| Audit (10) | The audit log at the bottom records publishing, rent changes, approvals, payments, reviews and completions. |

The model uses the same rules as the report, but enforces them in JavaScript rather than in PostgreSQL. It is a teaching model, not the full database.

## How to use

1. Choose a user in the top-right selector.
2. **Owner (Abhimanyu Sharma):** publish a listing, change the rent, approve or reject applications, and mark leases as completed.
3. **Tenant (Prahlad Dubey, Santosh Singh Tomar, Mohammad Jubaid):** search listings, apply, pay the deposit and rent, and review a property after leasing it.

Data is saved in the browser's local storage, so it stays after a refresh. Use **Reset demo data** to restore the sample data.

## Files

- `index.html`: the whole application (HTML, CSS and JavaScript in one file).
- `README.md`: this file.

## Deploy on GitHub Pages

1. Create a repository on GitHub, for example `real.estate.` or any name.
2. Upload `index.html` and `README.md` to the repository root.
3. Go to **Settings > Pages**, choose the `main` branch and the `/ (root)` folder, then save.
4. After a minute the site is live at `https://<username>.github.io/<repository-name>/`.

## Limitations

- Single browser only: data is not shared between users or devices.
- No login or password: the "Acting as" selector stands in for authentication.
- Not connected to PostgreSQL. The schema, triggers and transactions described in the report are not implemented here.
- Payments are recorded only. No payment gateway is connected.
