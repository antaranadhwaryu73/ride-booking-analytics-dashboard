# Ride Booking Analytics Dashboard

An interactive Power BI dashboard for exploring ride-booking performance, revenue, vehicle usage, cancellations, and customer experience using a dataset of 150,000 ride records from 2024.

## Short Description

Power BI dashboard analyzing 150K ride bookings to uncover trends in revenue, vehicle performance, cancellations, ratings, and customer behavior.

## Project Overview

This project uses Microsoft Power BI to turn ride-booking data into an interactive report. It is designed to help explore operational performance and understand patterns across booking status, vehicle categories, payment methods, locations, and customer/driver ratings.

## Dashboard Pages

The report currently contains seven pages:

| Page | Focus |
|---|---|
| Homepage | Report landing page and navigation |
| Overall | High-level booking overview and trends |
| Vehicle Type | Comparison across vehicle categories |
| Revenue | Revenue-related analysis |
| Cancelation | Booking cancellation analysis |
| Duplicate of Vehicle Type | Additional vehicle-type page present in the PBIX |
| Summary | Consolidated metrics and comparisons |

The Power BI file contains approximately 81 visual objects across these pages, including cards, charts, tables, slicers, images, and navigation elements.

## Dataset

**File:** `rideBookings.csv`

- **Records:** 150,000
- **Columns:** 21
- **Date coverage:** January 1, 2024 – December 30, 2024

### Main fields

| Category | Fields |
|---|---|
| Booking details | Date, Time, Booking ID, Booking Status |
| Customer and journey | Customer ID, Pickup Location, Drop Location |
| Vehicle | Vehicle Type |
| Ride timing | Avg VTAT, Avg CTAT |
| Cancellations | Cancelled Rides by Customer, Reason for cancelling by Customer, Cancelled Rides by Driver, Driver Cancellation Reason |
| Incomplete rides | Incomplete Rides, Incomplete Rides Reason |
| Financial and distance | Booking Value, Ride Distance, Payment Method |
| Ratings | Driver Ratings, Customer Rating |

## Dataset Snapshot

| Booking status | Records |
|---|---:|
| Completed | 93,000 |
| Cancelled by Driver | 27,000 |
| No Driver Found | 10,500 |
| Cancelled by Customer | 10,500 |
| Incomplete | 9,000 |
| **Total** | **150,000** |

### Vehicle categories

Auto, Go Mini, Go Sedan, Bike, Premier Sedan, eBike, and Uber XL.

### Payment methods

UPI, Cash, Uber Wallet, Credit Card, and Debit Card.

## Key Analysis Areas

- Booking volume and booking-status distribution
- Ride performance by vehicle type
- Revenue and booking-value patterns
- Customer and driver cancellation reasons
- Incomplete rides
- Ride distance and pickup/drop-off locations
- Driver and customer ratings
- Payment-method distribution
- Time-based booking trends

## Tools & Technologies

- **Microsoft Power BI Desktop** — report development and visualization
- **CSV** — source dataset
- **Power Query** — data import and transformation within Power BI, where applied
- **DAX** — calculations and measures within the report, where applied

## Getting Started

1. Download or clone this repository.
2. Keep `Rider project(1).pbix` and `rideBookings.csv` in the same project folder.
3. Open the `.pbix` file using Microsoft Power BI Desktop.
4. If Power BI asks for the data source location, select the included `rideBookings.csv` file and update the source path.
5. Refresh the report to load the data.

## Repository Structure

```text
ride-booking-analytics/
├── Rider project(1).pbix
├── rideBookings.csv
└── README.md
```

## Data Notes & Limitations

- Some columns contain blank values because they apply only to particular booking outcomes. For example, payment and fare fields may be unavailable for bookings that were not completed.
- The source contains repeated Booking ID values: 148,767 unique IDs across 150,000 rows. Validate repeated IDs before treating Booking ID as a unique key.
- The dataset covers 2024 and should not be interpreted as current, real-time ride activity.
- Metrics and conclusions should be checked against the report's filters and calculation definitions before being used for business decisions.

## Future Improvements

- Review and document all DAX measures.
- Validate relationships, filters, and KPI calculations.
- Investigate repeated Booking IDs and define a reliable record key.
- Add a data-quality page and clearer metric definitions.
- Capture dashboard screenshots and add them to the repository.

## Author

**Antaran Adhwaryu**

## Project Link 


https://app.powerbi.com/groups/me/reports/f138457e-2435-4b4d-88f6-63e625846d76?ctid=56c1d497-700b-49cf-8f8d-3dd6b20d522f&pbi_source=linkShare


---

If you find this project useful, consider giving the repository a star.
