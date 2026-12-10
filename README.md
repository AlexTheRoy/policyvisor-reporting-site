# PolicyVisor Insurance Group Reports

Static report site for PolicyVisor Insurance Group (#771), deployed on Vercel. Edition 12-10-26: all time, since launch on Jan 19, 2026 through Dec 10, 2026 (Dec 10 is a partial day).

- `index.html`: report hub (Campaign Reports, Website & Research)
- Campaign Overview, Auto, Home and Home (Weekend) campaign reports (file names carry the `All-Time` window token)
- Auto Marketplace: the lead marketplace campaign added Nov 24, 2026, reported on its own page (spend, leads by month and day, ad channels, GOAL lead status, outcomes from the uploaded lists matched by phone). It has no clicks and is never blended into the Auto campaign or into any quote funnel lead count, rate or CPA; the Overview adds it to the account totals only as labeled spend and leads
- Monthly Sales by Source & Aid, Source & ZIP Sales (with the ZIP sales CSV), Lead-to-Sale Gap Analysis, Inbound Call Review
- Most Valuable Prospect: GOAL Analytics attributes holding the most Auto and Home (Home plus Home Weekend) binds, with the lowest CPA marked among values with 2 or more binds (hour in Eastern time)
- Website SEO audit of policyvisor.com, Pennsylvania flood and winter storm risk, Pennsylvania demographic research and its ZIP data CSV (research content prepared Oct 12, 2026, file names stay 11-13-26, unchanged in this edition)
- `vercel.json`: clean URLs, security headers, `noindex`, redirects from the earlier 11-23-26, 11-13-26, Last-3-Months-11-13-26 and 10-12-26 file names straight to the current files

Notes:

- GOAL receives only Quoted and Sold events (no Contacted pixel), so contact rate is not shown.
- Sales are matched to leads from the 13 conversion lists (Feb 12 to Dec 10, 2026; the Dec 10 file was uploaded twice), by phone and by name plus ZIP, and compared with GOAL's Quoted (376) and Sold (63) events on the Lead-to-Sale Gap Analysis. Sales not yet in a list are not counted.
- The Dec 10 list marks Quoted only on the 69 rows also marked Sold, so quotes given since Nov 13 that have not sold are not in GOAL yet. The fewest-quotes ad channel ranking on the Monthly page therefore counts leads through Nov 13.
- No Producer Pipeline page: the lists from Aug 14 on have no producer column. Producer is known for 41 of the 60 sales tied to a lead record, and for none of the 19 on leads since Jul 24 and none of the recent quotes, so a producer view would misstate recent months.
- Campaign 2457 (Auto) never had spend; Auto (2458) and Home (Weekend) started in May, and Home was the only campaign from Jan 19 to Apr 30. Auto Marketplace (3324) was added Nov 24 and its first leads arrived Nov 30.
- Monthly figures: Jan starts on Jan 19 and Dec runs through the morning of Dec 10. Partial months are shown as recorded.
