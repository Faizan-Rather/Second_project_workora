Customer Churn Analysis

Current State of Cancellations: Our dataset shows an overall baseline churn rate of 33.14%. This indicates a significant portion of our subscriber base is cancelling their plans, impacting recurring revenue.

Behavioral Analysis & Engagement Levels: By evaluating user activity metrics against cancellation status, a clear trend emerges regarding customer engagement. Based on our behavioral analysis chart, users who exhibit lower levels of tenure are dramatically more prone to abandoning the platform. High engagement in this metric strongly correlates with long-term subscription retention, as the data clearly demonstrates that retained customers (0) have a significantly higher average tenure compared to those who churned (1), who tend to cancel early in their subscription lifecycle.

Key Drivers of Churn: To pinpoint the exact patterns behind cancellations, a machine learning classification model was trained on the customer attributes. The analysis identified the following top 3 key factors as the primary drivers of customer churn:

=> MonthlyCharges (Highest impact) : Price sensitivity is the leading cause of cancellation, meaning customers with higher monthly bills are the most likely to leave.

=> TotalCharges : The cumulative amount a customer has spent also heavily influences churn, closely tying financial commitment to cancellation risk.

=> Tenure : As seen in our behavioral chart, how long a customer has been with us plays a massive role; newer accounts are highly vulnerable.

Recommendation: Based on these findings, customer success teams should proactively target accounts showing drops in these specific behavioral metrics before the subscription lifecycle reaches a cancellation point. Financial intervention strategies, such as offering discounts, optimized billing plans, or targeted loyalty incentives for high-billing or newer accounts, could significantly improve retention.
