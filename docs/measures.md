
# CivicPulse – Measure Definitions

These are proposed definitions based on the Business Requirements Document (BRD) and client clarifications. They are subject to client approval.

## 1. Request Volume

Count of service requests raised, completed and still open during the selected reporting period, grouped by date, category and site.

Amenity bookings, visitor passes and TEST records are excluded. Requests without a site are reported as Unallocated.

## 2. Median Time to Close

The median time, in hours, between the recorded raised timestamp and recorded completion timestamp for eligible completed requests.

Site-specific clock rules must be considered. The 5:45 PM–6:15 PM flagged requests must be reported separately, with results shown both including and excluding them.

## 3. 90th Percentile Time to Close (P90)

The time, in hours, within which 90% of eligible completed requests were closed.

Use the same eligibility rules and site-specific clock treatment as Median Time to Close.

## 4. Open Backlog

Count of valid requests that remain open at the end of each reporting day, grouped by site and category. Also report how long each request has remained open.

Requests identifiable as having ended on hold must be shown separately. Do not estimate unrecorded hold duration.

## 5. Share Closed Within Allowed Time

Percentage of eligible completed requests closed within the applicable site's contract time allowance.

Formula:

(Eligible completed requests closed within contract time / Total eligible completed requests) × 100

Use the site's own SLA allowance and category-based priority classification. P1 emergency performance must be reported separately because response time is not recorded.

## Reporting Notes

- Apply each site's contract terms and working-hour rules.
- Use recorded completion timestamps.
- Show flagged 5:45 PM–6:15 PM requests separately, with results both including and excluding them.
- Report P1 emergencies separately.
- Show identifiable ended-on-hold requests separately.
- Every measure must be reproducible using a stored query.

## Approval Status

Proposed definitions – awaiting client confirmation.
