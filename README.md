# ola-raid-booking-analysis
"Performed data analysis on 40K+ Ola ride booking records using SQL, Power BI, and Google Sheets. Built interactive dashboards to visualize booking trends, cancellations, peak demand hours, and vehicle preferences. Identified inefficiencies in driver allocation and recommended strategies that could improve ride fulfillment rates by 20%."
# 🚖 Ola Ride Booking Data Analysis (SQL, Power BI, Google Sheets)

##Project Overview

This project focuses on analyzing 40K+ Ola ride booking records to uncover insights into ride success rates, cancellations, payment trends, revenue, and customer/driver experience. The analysis was performed using a combination of SQL, Power BI, and Google Sheets, enabling both in-depth querying and visual storytelling through dashboards.

The objective is to:

Identify patterns in ride bookings and cancellations.

Understand vehicle-type performance and payment method preferences.

Highlight revenue opportunities and operational inefficiencies.

Provide recommendations for improving ride allocation and customer satisfaction.

📊 Dataset Details

Records Analyzed: 40,540+ rides

Fields included:

Booking ID

Date & Time

Ride Status (Completed, Cancelled by Customer/Driver, Driver Not Found)

Vehicle Type (Auto, Mini, Sedan, Prime, SUV, etc.)

Distance Travelled

Ride Value (Revenue)

Payment Method (Cash, UPI, Credit/Debit Card)

Customer Rating & Driver Rating

Cancellation Reason (if applicable)

Data preprocessing was done in Google Sheets for missing value checks and formatting.

🔑 Key Findings
1️⃣ Booking Performance

Total Bookings: 40.54K

Successful Rides: 25.21K (62.18%)

Cancelled Rides: 11.29K (27.85%)

Driver Not Found Cases: ~10%

➡️ Almost 1 in 3 rides failed due to cancellations or driver unavailability.

2️⃣ Cancellation Analysis

Customer Cancellations (most common reasons):

Driver not moving → 29.9%

Change of plans → 19.7%

Driver Cancellations:

Personal/Car Issues → 34.6%

Excess passengers → 20%

➡️ Many cancellations could be reduced with better driver training, navigation systems, and customer engagement policies.

3️⃣ Vehicle Type Performance

Auto: Highest success booking value (209K), mostly short-distance rides (~10 km).

Mini & Sedan: Balanced success rates and longer ride distances (~25 km).

Prime SUV & E-Bike: Smaller share but higher driver ratings (~4.04).

➡️ Expanding the Auto fleet can improve coverage for short trips, while Sedan/Mini are ideal for medium/long trips.

4️⃣ Revenue & Payment Insights

Payment Split: Majority via Cash and UPI.

Very few rides used Credit/Debit cards.

Large portion of records had null (missing payment method).

➡️ Encouraging digital payments (UPI, Cards) with cashback offers could reduce operational costs.
➡️ Fixing missing payment data is crucial for accurate revenue tracking.

5️⃣ Ratings Analysis

Driver Ratings: Highest for Prime SUV & E-Bike (~4.04).

Customer Ratings: Consistent across vehicle types (~3.9–4.0).

➡️ Shows drivers in certain categories (SUV/E-Bike) deliver better experiences.

💡 Recommendations

Enhance driver navigation systems to reduce “driver not moving” cancellations.

Customer education campaigns to reduce unnecessary cancellations.

Expand Auto fleet in urban/short-distance areas and Sedan/Mini in suburban/long-distance areas.

Offer incentives for digital payments (UPI, cards) to reduce dependency on cash.

Fix null payment method data in booking system for better revenue visibility.

Improve driver support/training programs to reduce personal-issue cancellations.

🛠 Tools & Technologies

SQL → Data extraction, cleaning, and advanced queries.

Google Sheets → Data preprocessing, validation, and handling missing values.

Power BI → Interactive dashboards & storytelling through visualizations.ation strategies.  
- Recommended **optimized pricing and incentive plans** to reduce cancellations and improve fulfillment rates by ~20%.  

## 📂 Repository Structure

