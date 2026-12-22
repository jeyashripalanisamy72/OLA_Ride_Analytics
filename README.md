# OLA Ride Analytics -- Booking, Revenue & Customer Experience Analysis

A Power BI data analytics project exploring Ola ride-booking activity,
vehicle-type performance, booking value, payment methods, cancellations,
and customer/driver ratings.

------------------------------------------------------------------------

## Project Overview

**OLA Ride Analytics** uses ride-booking data to build an interactive
business intelligence report in Microsoft Power BI. The report is
designed to help explore operational and customer-experience indicators
across five dashboard pages:

1.  **Overall** -- booking activity and booking-status overview.
2.  **Vehicle Type** -- comparisons across vehicle categories.
3.  **Revenue** -- booking value, payment methods, and ride-distance
    analysis.
4.  **Cancellation** -- customer- and driver-related cancellation
    information.
5.  **Rating** -- customer and driver rating indicators.

The supplied dataset contains **103,024 records** for **July 2024**. The
cleaned dataset retains the original records and removes two unnecessary
columns.

## Project Objectives

-   Explore ride-booking activity and booking outcomes.
-   Compare booking and ride-distance indicators across vehicle types.
-   Analyse booking value by payment method.
-   Review customer and driver cancellation patterns.
-   Examine customer and driver ratings.
-   Present key indicators in an interactive Power BI report.
-   Support data-driven investigation of ride operations and customer
    experience.

## Tools & Technologies

  -----------------------------------------------------------------------
  Tool / Technology                   Purpose
  ----------------------------------- -----------------------------------
  Microsoft Power BI Desktop          Dashboard development and data
                                      visualization

  Power Query                         Data preparation and transformation

  CSV / Excel                         Cleaned dataset formats

  Git and GitHub                      Version control and project
                                      documentation
  -----------------------------------------------------------------------

## Dataset

### Dataset summary

  Item                     Details
  ------------------------ --------------------------------------
  Dataset domain           Ride booking and mobility operations
  Reporting period         July 1--31, 2024
  Records                  103,024
  Columns after cleaning   19
  Main file                `ola_dataset_cleaned.csv`
  Excel version            `ola_dataset_cleaned.xlsx`

### Fields included

  Field                          Description
  ------------------------------ ----------------------------------------
  `date`                         Booking date
  `time`                         Booking time
  `booking_id`                   Booking identifier
  `booking_status`               Status of the booking
  `customer_id`                  Customer identifier
  `vehicle_type`                 Vehicle category
  `pickup_location`              Pickup location
  `drop_location`                Drop-off location
  `v_tat`                        Vehicle-related turnaround-time field
  `c_tat`                        Customer-related turnaround-time field
  `canceled_rides_by_customer`   Customer cancellation information
  `canceled_rides_by_driver`     Driver cancellation information
  `incomplete_rides`             Incomplete ride indicator
  `incomplete_rides_reason`      Reason recorded for an incomplete ride
  `booking_value`                Booking value
  `payment_method`               Payment method
  `ride_distance`                Ride distance
  `driver_ratings`               Driver rating
  `customer_rating`              Customer rating

> **Data note:** The field descriptions follow the names and apparent
> purpose of the columns. Confirm the source data dictionary before
> using turnaround-time fields or cancellation indicators for formal
> operational reporting.

## Data Cleaning

The raw dataset was reviewed and prepared for analysis.

  Cleaning check                     Result
  ------------------------------- ---------
  Original records                  103,024
  Records after cleaning            103,024
  Original columns                       21
  Columns after cleaning                 19
  Exact duplicate rows detected           0
  Unnecessary columns removed             2

Cleaning actions:

-   Removed the fully empty `Unnamed: 20` column.
-   Removed `Vehicle Images`, which contained spreadsheet error values
    (`#NAME?`) rather than usable analytical data.
-   Standardized column names to lowercase `snake_case` for easier use
    in analytics and database workflows.
-   Trimmed surrounding whitespace from text values.
-   Converted the `date` field to a date value and standardized the
    `time` field.
-   Converted relevant numeric fields to numeric data types.
-   Preserved missing values as blank / null rather than inventing
    replacement values.

**Missing-value handling:** Missing values were not automatically
filled. Some fields may legitimately be blank for particular booking
statuses---for example, a rating may not exist for a cancelled or
incomplete ride. Review missingness in context before calculating
averages or percentages.

## Dashboard Pages

### 1. Overall

Provides a high-level view of booking activity and booking outcomes. The
page includes booking activity over time, booking-status distribution,
and date filtering.

### 2. Vehicle Type

Supports comparison of vehicle categories using booking-value and
ride-distance indicators.

### 3. Revenue

Explores booking value by payment method, ride-distance patterns by
date, and booking/customer details.

### 4. Cancellation

Presents customer- and driver-related cancellation information and a
cancellation-percentage indicator.

### 5. Rating

Provides customer and driver rating indicators, with report context such
as vehicle type and date.

## Business Questions

The report can be used to investigate questions such as:

1.  How does booking activity change over the selected dates?
2.  What is the distribution of booking statuses?
3.  How do booking values compare across vehicle types?
4.  How does ride distance vary by vehicle category?
5.  Which payment methods are associated with higher booking value?
6.  What cancellation patterns are recorded for customers and drivers?
7.  What customer and driver rating patterns are visible?
8.  Do rating or booking-value patterns differ by vehicle category?

## Key Performance Indicators

Potential indicators for reviewing the report include:

-   Booking count
-   Total booking value
-   Total ride distance
-   Booking-status distribution
-   Customer cancellation count or percentage
-   Driver cancellation count or percentage
-   Customer rating
-   Driver rating

The aggregation and denominator used for each measure should be checked
in the Power BI model. For example, an average rating should exclude
invalid or missing rating values, and cancellation percentages should
use a clearly defined eligible-booking denominator.

## Repository Structure



``` text
ola-ride-analytics/
├── README.md
├── data/
│   ├── ola_dataset_cleaned.csv
│   └── ola_dataset_cleaned.xlsx
├── powerbi/
│   └── OLA_Ride_Analytics.pbix
└── docs/
    └── project-documentation.docx
```

## Dashboard Screenshots
## Overall
<img width="761" height="428" alt="overall" src="https://github.com/user-attachments/assets/779449b6-22f4-47c5-bc25-d5f2ab3cc317" />

## Vehicle Type
<img width="753" height="472" alt="vehicle_type" src="https://github.com/user-attachments/assets/1e661c44-ca3e-4071-a7fb-c502f5aa6938" />

## Revenue
<img width="763" height="479" alt="Revenue" src="https://github.com/user-attachments/assets/2b6dd584-bd06-43a5-b55f-2599479f1f66" />

## Rating
<img width="756" height="460" alt="Rating" src="https://github.com/user-attachments/assets/49054478-b177-4c46-9596-51a63bbd5b0f" />

## Cancellation
<img width="760" height="429" alt="cancellation" src="https://github.com/user-attachments/assets/b0183140-1669-48e8-8105-c8e55ea1da42" />





## How to Use the Project

1.  Clone or download this repository.
2.  Open `ola_dataset_cleaned.csv` or `ola_dataset_cleaned.xlsx` in
    Power BI Desktop.
3.  In Power BI, select **Get Data** and choose the relevant file
    format.
4.  Load the cleaned dataset and verify the column data types.
5.  Open the `.pbix` report from the `powerbi/` folder, if included.
6.  Use the report's date filters and page navigation to explore the
    five dashboard sections.
7.  Validate measures and visual totals against the loaded dataset
    before presenting findings.

## Insights & Recommendations

The dashboard provides a basis for investigating booking trends,
vehicle-category comparisons, booking value, cancellations, and ratings.
Final insights should be written only after checking the actual visual
values and filter context.

Possible areas for further investigation include:

-   Monitor changes in booking activity over time.
-   Compare vehicle categories before making fleet or service decisions.
-   Investigate cancellation patterns and their recorded reasons.
-   Review payment-method trends.
-   Monitor customer and driver ratings to identify service-quality
    opportunities.

These are investigation areas, not confirmed findings or causal
conclusions.

## Limitations

-   The dataset supplied for this project covers July 2024 only.
-   The report is based on the fields available in the supplied dataset.
-   Missing values are retained and may affect measures if they are not
    handled appropriately.
-   The exact business definitions of some operational fields should be
    confirmed with the original data provider.
-   The report should not be described as real-time monitoring unless
    its data-refresh configuration confirms that capability.
-   Findings from one month should not automatically be generalized to
    other periods.

## Future Enhancements

-   Add data from additional months to support time-series comparisons.
-   Define and document consistent DAX measures for bookings, revenue,
    cancellations, and ratings.
-   Add drill-through pages for vehicle and booking-status
    investigation.
-   Add data-quality checks and a documented refresh process.
-   Compare monthly performance after validating that definitions and
    source coverage are consistent.

## Author Details

  -----------------------------------------------------------------------
  Field                               Details
  ----------------------------------- -----------------------------------
  **Student Code**                    AF05360828

  **Student Name**                    Jeya Shri P

  **Training Organization**           Anudip Foundation

  **Course**                          ANP-D8286 Data and Business Analyst
                                      with AI

  
  -----------------------------------------------------------------------

------------------------------------------------------------------------

