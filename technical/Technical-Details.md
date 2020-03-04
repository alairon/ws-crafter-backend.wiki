[![home icon](img/text-16px/home.svg) Home](home) ➤ ![book-open icon](img/text-16px/book-open.svg) Technical Details

## Packages
This project is developed entirely with Node.js serving the backend. Here's a list of the packages used in the backend as of 2020-03-03:

Core Dependencies | npm Version
--- | ---
express | 4.17.1
mysql | 2.18.1
sql-template-strings | 2.2.2

Dev Dependencies | npm Version
--- | ---
chai | 4.2.0
eslint | 6.8.0
eslint-config-airbnb-base | 14.0.0
eslint-plugin-import | 2.20.1
eslint-plugin-react | 7.18.3
mocha | 7.1.0

## Database
WS Crafter makes use of MySQL 8 Community for its database needs. There is currently one defined database: `wsCards_en`, which you can [read the documentation](Database-Documentation) of.

## API
Content is served to the requester using Express.js. As this project hasn't gotten to a point where users can create their own decks, the API will only support `GET` requests.