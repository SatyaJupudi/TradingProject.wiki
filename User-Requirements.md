**# User Requirements**

**- Monitor live market data**
Database connection that takes in feed data and stores it in a MySQL database.
UI can then grab this data and show the trader it in a graph representation.

**- Create automated-trading strategies. User can activate strategies using the live market data as a reference.**
Two moving point average (short-term trends)
Bollinger Bands (Volatility of stock)

**-Monitor ongoing trading performed by active strategies**
Display Graph of prices
Display current stock price

**-De-activate, adjust, and/or re-activate strategies**
Ability to select strategy
Adjust variables (e.g. change the moving point average)
Ability to start strategy fresh or continue using stale data.

**- Analyse performance of automated trading**
Display current profit/loss


**# Technical Requirements**

**User interface**
HTML webpage with Java and JavaScript functionality.

Jquery
- Clientside scripting.
- Handles events purely in JavaScript.
- Improves cross-browser compatibilities.

JavaScript graphing library for stock tracking for algos.


**Core Business Logic**
Java feeder checker that gets data from Yahoo feed.

Java based algormithms to check and initiate trades. Creates record in database when trade takes place with necessary details.

MySql database to store necessary details (See database spec).


**Persistence**
Serverlets and JSP pages to get requests and send responses to Database.

Logging mechanism to log any errors that may occur in the system. 
slf4j (simple logging facade for Java) with Logback

**Testing**
Junit for unit testing in Java
Manual Testing for web pages


# **Architecture**


**Database ERD**


**Java UML**
