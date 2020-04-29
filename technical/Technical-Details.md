[![home icon](img/text-16px/home.svg) Home](home) ➤ ![book-open icon](img/text-16px/book-open.svg) Technical Details

## Packages
This project is developed entirely with Node.js serving the backend. Here's a list of the packages used in the backend as of 2020-04-29:

Core Dependencies | npm Version
--- | ---
body-parser | 1.19.0
cors | 2.8.5
dotenv | 8.2.0
express | 4.17.1
pg | 8.0.3

Dev Dependencies | npm Version
--- | ---
chai | 4.2.0
eslint | 6.8.0
eslint-config-airbnb-base | 14.1.0
eslint-plugin-import | 2.20.2
eslint-plugin-react | 7.19.03
mocha | 7.1.2

## Database
WS Crafter makes use of Postgres 12 for its database needs. There is currently one defined database: `cards_en`, which you can [read the documentation](Database-Documentation) of.

## API
Content is served to the requester using Express.js. As this project hasn't gotten to a point where users can create their own decks, the API will only support `GET` requests and `POST` requests when inserting a card into the database.