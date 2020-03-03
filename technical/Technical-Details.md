[![home icon](img/text-16px/home.svg) Home](home) ➤ ![book-open icon](img/text-16px/book-open.svg) Technical Details

## Database
WS Crafter makes use of MySQL 8 Community for its database needs. There is currently one defined database: `wsCards_en`, which you can [read the documentation](Database-Documentation) of.

## API
Content is served to the requester using Express.js. As this project hasn't gotten to a point where users can create their own decks, the API will only support `GET` requests.