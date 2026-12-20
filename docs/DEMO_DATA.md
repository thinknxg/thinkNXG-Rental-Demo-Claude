# thinkNXG Rental demo data (AED)

A ready-to-load demo dataset for UAE / GCC formwork, scaffolding and shoring hire, priced in AED.

```bash
bench --site <site> execute thinknxg_rental.demo.demo_data.load                 # load
bench --site <site> execute thinknxg_rental.demo.demo_data.load --kwargs '{"company": "My AED Company"}'
bench --site <site> execute thinknxg_rental.demo.demo_data.clear                # remove it again
```

The site needs ERPNext v16 and thinkNXG Rental installed. The loader uses an existing company whose currency is AED, or
creates **thinkNXG Demo Rentals LLC** (AED, United Arab Emirates). It is safe to run twice: every record is looked up first.
Each section runs on its own, so one failure is printed and logged (Error Log) without stopping the rest.

| Area | What you get |
|---|---|
| Yards | Dubai (Jebel Ali), Abu Dhabi (Mussafah), Sharjah (Industrial Area 4) as own rental warehouses |
| Items | 22 rental items (`DM-` prefix) in Formwork, Scaffolding, Shoring and Props, Accessories, each with a Rental Item Profile (daily / weekly / monthly AED rates, deposit, replacement, repair and loss charges) and opening stock |
| Job Types | Aluminium wall formwork, slab table set, cuplock bay, shoring tower |
| Parties | 8 customers with 15-digit TRNs, 10 projects and rental sites, 2 customer rate cards, 2 cross hire suppliers |
| Hire flow | active scaffolding hire with partial return and monthly billing; active formwork hire; weekly shoring hire; a 5% Hire Order discount; returns inspected on the Hire Off-Hire Note (repairable and beyond-repair units); a completed hire with a Rental Damage Settlement and closure; an approved Hire Order Amendment raising a quantity; a reserved hire starting in 9 days; one open and one draft Hire Order; a short daily-rate hire |
| Job type contracts | Hire Order Contracts (5% VAT on each job line, one with a 3% discount) billed *At Contract End* and *On Erection*, with Job Completion Reports that are within contract, in excess and dismantled; one signed contract with nothing delivered yet |
| HOC amendment | an approved Hire Order Contract Amendment (wall formwork quantity and rate revised, a cuplock line added with a one-time charge) and a Job Completion Report on the added line (revision 1) |
| Subcontracting | 3 approved subcontractors with compliance documents, a rate agreement, 4 work orders (in progress, sent to the subcontractor, pending approval, draft), daily progress reports, an inspection, a material issue, an approved extra-work variation and a settlement with its Purchase Invoice |
| Cross hire | shoring towers short in the yards, cross hired from a supplier (Cross Hire Order, Purchase Order, receipt) and delivered to the customer site |

Customer and supplier names are fictional. Dates are relative to the day you load, so the data always looks current.
`clear` cancels and deletes what `load` created (by the `DM-` / `DEMO-` markers and demo customer names); the company, yards and item groups stay.

## Compatibility

Targets thinkNXG Rental `main` after PR #50 (`feature/hire-workflow-enhancements-v16` merged): inspection is recorded on the Hire Off-Hire Note (the Rental Return Inspection document no longer exists), plus Hire Order Amendments, Hire Order discount and VAT, Hire Order Contract amendments and Rental Subcontracting.
On an older build the amendment and subcontracting sections report their error and are skipped; everything else still loads.
