## Group-Project

Full report: https://docs.google.com/document/d/1-eEG3mevf1wg0b--lXHDUuTQw4iQZsIAE_hQZfvoHE4/edit?usp=sharing

### Summary:
We were given historical sales data for 1115 drugstores that belong to a company called Rossmann. Our aim was to analyse the data to answer research questions and create a forecasting model that can predict sales for the next month.

#### Key EDA Findings: 

Promotions are an important variable that is associated with an increase in sales. 

Sales varied across weekdays and months. Monday had the highest average daily sales, while Saturday had the lowest. December also showed the highest monthly average sales in both 2013 and 2014.

Store types and assortment categories showed variations in their sales distributions, indicating that categorical store information could be useful in prediction models.
The analysis showed that both sales and customer counts were right-skewed

School holidays showed a relatively small relationship with sales, but total weekly sales were higher on weeks close to State Holidays like Christmas. 

#### Research Questions: 

1. How does assortment type and store type affect sales? Store type d and assortment c had the highest median sales per customer, while stores with type b assortment b had the lowest sales per customer. Overall, type b stores had the lowest median sales per customer, while type d stores had the highest median sales per customer. 
2. How does promo affect customer behaviour? Sales and sales per customer were higher on days where there was a promotion. 
3. Does proximity to a competitor affect sales linearly or does the correlation reduce once store type is controlled? There is a very weak negative linear relationship between competition distance and sales. However, there may be a more complex non-linear relationship present between sales and competition distance. 
4. Will sales on state holidays have a similar trend to that of school holidays? School holidays do not seem to have much effect on sales, whereas periods near state holidays like Christmas have higher weekly total sales.

#### Feature Engineering: 

1. Is Promo2Active - value equals 1 when a store participates in promo2, the programme has started and the month is listed in promointerval. Otherwise its value is 0. 
2. Cyclical month/day of week - sine and cosine functions were used to make month and day of the week cyclical. 

#### Modelling: 
Only the top 20% best performing stores were used for modelling. We used six different models to predict sales for the next month: LightGBM, Random Forest, MLP, LASSO Regression, Ridge Regression and Multivariate Linear Regression. 
LightGBM performed the best with a testing R² of 0.889 and was used as our final forecasting model. The model was robust for different testing periods as well. 
We then measured feature importance by permutation for the LightGBM. Store had the greatest predictive importance, followed by Promo and CompetitionDistance. 

#### Conclusion: 
To increase sales, Rossman stores should do more promotions. The stores need more staff during promotions and near holidays like Christmas and Easter. To maximise sales for future stores, they should create stores of type d, as these had the highest median sales per customer. 
Using the LightGBM Rossman stores can forecast sales for the next month. 
