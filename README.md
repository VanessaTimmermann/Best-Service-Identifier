# Best-Service-Identifier
Building a dashboard for a small company to identify best delivery service using past performance data.

### Overview

The client&mdash;a local, small business&mdash;asked for an analysis on future strategy in regards to the delivery companies used.

They provided historic data of various companies they used with records on several metrics, such as:
- Weather conditions
- Delivery mode
- Delivery vehicle
- Customer location
- Product type (e.g. cosmetics, pharmacy, car parts, groceries)


The key insight required was which provider offered the best service but they were open in regards to further insights generated from the data.

They are hoping that there is a way for them to pick a supplyer&mdash;where needed based on conditions&mdash;to offer the best service to users.

### The Dashboard

I created an interactive dashboard for the client to use and identify the best service depending on serveral slicers.

The dashboard provides the weather report for the client's location for today and the next two days. This allows them to individually set the expected conditions ans see which service provider has the best performance. It also shows the average delay and average delivery rating so that expectations can be set. 

I provided this along with a detailed brakedown of the finidings and recommendations [summarised below](#insights).

<p>
  <img width="750" alt="Dashboard overview" src="https://github.com/user-attachments/assets/e27ff1e9-ed3f-4f8a-b22b-81adb91b4f1a" />
</p>

As the client was vague with their requirements and were mainly interested in data exploration, if they require adjustments or a more specific dashboard following my insights, this can be provided at a later point.

#### The Dashboard in Use

With the formatting within the dashboard to be responsive to the selections made, performance can quickly be evaluated. The main focus is on 

<p>
  <img width="400" alt="Adverse conditions" src="https://github.com/user-attachments/assets/df8cf13c-66d7-4cfa-9cde-d85c49e6f1fa" />
  <img width="400" alt="Good Conditions" src="https://github.com/user-attachments/assets/d6c32337-17fa-4eef-ad96-b6663fa1f92e" />
</p>

#### Insights

Overall, Express deliveries are rated worst with an average of 2.72 stars and only 26% successful deliveries. Same day deliveries average 3.54 stars and 67.5%, whilst two day deliveries have aa 99.6% success rate and average 4.18 stars. Standard deliveries havea 100% success rate but also only average at 4.22 stars, so two day deliveries and standard deliveries are parctically en par.

- Delays are mostly affected by adverse weather conditions (Storm>Rain>Fog)
- Practically no variation between providers or product types.
- Delays and failure of delivery have the highest impact on the rating
- Delayed and failed deliveries have a maximum of 3 stars

#### Suggestions

There are three main suggestions that can be drawn from the insights generated.

##### 1. Drop Express Deliveries
Express Deliveries do not appear to offer any benefit and have an overall success rate of only 26% with around 3/4 of deliveries being delayed or failed. This in turn leads to low ratings, which may impact your own service ratings and may reduce the number of repeat customers.

##### 2. Find Trusted Delivery Companies
Given the minimal variation in ratings between the delivery companies, it may be beneficial to find one or two trusted suppliers that you may be able to arrange special terms with or dedicated pick-ups. If you find a company aligned with your own business values (e.g. exclusive use of EV vehicles) you could tie this in with your brand, potentially driving sales and customer retention.

##### 3. Evaluate Which Delivery Services to Offer for Certain Categories
Depending on the company strategy, it may be worth to reevaluate what delivery services are offerd per product category. For example, groceries may be best to only be delivered via "Same Day" or a "Next Day" delivery mode if available, given that it may contain perishable items. Simialrly, furniture may not require "Express" or "Same Day" delivery modes.
