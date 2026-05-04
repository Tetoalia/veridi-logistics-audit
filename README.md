# Veridi Logistics — Delivery Performance Audit

## A. Executive Summary

Analysis of 96,476 delivered orders from the Olist Brazilian E-Commerce dataset reveals that 7.8% of orders are delivered late (3.6% Late + 4.2% Super Late). Late deliveries have a devastating impact on customer satisfaction, on-time orders receive an average review score of 4.29/5, while super late orders crash to 1.79/5. Northern and Northeastern states (AL at 23.9%, MA at 19.7%, PI at 16.0%) are disproportionately affected, likely due to distance from distribution centers. The problem peaked in March-April 2018, with 18.6% of orders arriving late.

## B. Project Links

- **Notebook:** https://colab.research.google.com/drive/1ResfXhgMsnALbQ3F2HozJ6jXAeItiH3n?usp=sharing
- **Dashboard:** https://datastudio.google.com/reporting/bf86c5aa-978b-402e-acba-0df9c7bd559c
- **Presentation:** https://docs.google.com/presentation/d/117sUFr-mXiyM3uqpTl8HEkLESpYEIPdpBQE8SmNchfM/edit?usp=sharing

## C. Technical Explanation

### Data Cleaning
- Loaded 4 core CSV files: Orders, Reviews, Customers, and Products
- Deduplicated reviews (removed 551 duplicate reviews) to prevent row multiplication during joins
- Joined Orders + Reviews + Customers on shared keys (order_id, customer_id), verified no row duplication (99,441 rows maintained)
- Converted date columns to datetime format and calculated delivery delay in days
- Classified orders as On Time, Late (1-5 days), or Super Late (>5 days)
- Excluded 2,965 undelivered/canceled orders from analysis

### Candidate's Choice: Monthly Late Delivery Trend
I added a monthly time series showing the % of late deliveries over time, filtered to months with 100+ orders to remove noisy outliers. This matters because the CEO needs to know if the problem is worsening, it directly informs how urgently to invest in logistics improvements. The analysis revealed a clear spike in early 2018 (peaking at 18.6% in April), suggesting a systemic issue during that period.
