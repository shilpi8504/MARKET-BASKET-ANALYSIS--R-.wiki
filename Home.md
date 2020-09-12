Welcome to the MARKET-BASKET-ANALYSIS--R- wiki!

A market basket analysis or recommendation engine  is what is behind all these recommendations we get when we go shopping online or whenever we receive targeted advertising. The underlying engine collects information about people’s habits and knows that if people buy Liquor and red wine, they are usually also interested in bottled beer. So, the next time you go to the supermarket and liquor and red wine, be ready to get a recommendation for some bottled beer!

A typical analysis goal when applying market basket analysis it to produce a set of association rules in the following form: IF {Liquor, red wine,} THEN bottled beer

The first part of the rule is called “antecedent”, the second part is called “consequent”. A few measures, such as support, confidence, and lift, define how reliable each rule is. The most famous algorithm generating these rules is the **Apriori algorithm** .

We have split this use case into two parts. First we will build the required association rules on a set of example transactions; second, we deploy the rule engine in a productive environment to generate recommendations for new basket data and/or new transactions.