[![home icon](img/text-16px/home.svg) Home](home) ➤ [![book-open icon](img/text-16px/book-open.svg) Technical Details](Technical-Details) ➤ ![database icon](img/text-16px/database.svg) Database Changelog

## Revision 7
 * Added `DD` (Demo Deck) rarity to row `card_rarity` in table `general`.

## Revision 6
 * Added additional rarities to row `card_rarity` in table `general`.

## Revision 5
 * Added row `series_set` to table `meta` to allow sets with different `set_name` values to be constructed under the Neo-Standard specification.

## Revision 4
 * Modified rows pertaining to the card's trigger to better reflect the three card types.
 
## Revision 3
 * Added rows to `Errata`, `Climax`, and `Restrictions` tables
 * Improved naming of rows to make it readable

## Revision 2
 * Created `Character`, `Event`, `Climax`, `Errata` tables
 * Removed `Level`, `Cost`, `Icon`, `Power`, `Soul`, `Traits` 1/2 from the main table and inserted them into rows into both `Character` and `Event` tables
 * Renamed the `wsCards` database into the `wsCards_en`

## Revision 1
  * Removed Ability flags from the main table to reduce clutter in the table
  * Removed the all data pertaining to JP cards from from the `wsCards` database

-----