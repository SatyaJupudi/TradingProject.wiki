# Database Design 

Five tables:   
1) Trades  
2) StockSymbols   
3) SubscribedStocks    
4) MovingAverages    
5) Profit  

## Columns and description

### Trades
This table is saves the information of a buy trade. This table contains:
- symbol (varchar)
- trade_type (varchar)
- price (varchar)
- shares (varchar
- ts (timestamp)

### StockSymbols
This table stores the symbols and corresponding company names that can be traded on the London Stock Exchange. This table contains:
- symbolname (varchar)
- companyname (varchar)
- subscribed (varchar)

### SubscribedStocks
This table stores the list of stocks that are subscribed with there bid, ask and timestamp from the Yahoo financial feed. This table contains:
- symbol (varchar)
- bid (varchar)
- ask (varchar)

### MovingAverages
This table stores the short and long moving averages from the algo. This table contains:
- symbol (varchar)
- long_average (varchar)
- short_average (varchar)
- ts (timestamp)

### Profit
This table stores the Profit from trades. This table contains:
- symbol (varchar)
- profit (varchar)
- ts (timestamp)
