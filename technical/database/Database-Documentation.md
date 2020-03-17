[![home icon](img/text-16px/home.svg) Home](home) ➤ [![book-open icon](img/text-16px/book-open.svg) Technical Details](Technical-Details) ➤ ![database icon](img/text-16px/database.svg) Database Documentation

# wsCards_en

### Tables

**Set Information**<br>
[Meta](#Meta)

**Card Information**<br>
[General](#General-Columns) | [Characters](#Characters) | [Event](#Event) | [Climax](#Climax) | [Abilities](#Abilities)

**Special Fields**<br>
[Errata](#Errata) | [Restrictions](#restrictionsban-list) 

---

### Meta
[![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> General](#General-Columns)

This table contains information about the set.

Column | Data Type | Valid Values | Constraints | Description
--- | --- | --- | --- | ---
set_id | varchar | XXX | [PK][NN][UQ] | The alphanumeric string identifying the set
set_name | varchar | Any string | [NN][UQ] | The set's name
set_number | smallint | Any numeric value less than 32767 | | The number identifying the set. Some cards do not have a set number, but for those that do, it's found immediately after the side identifier
set_side | boolean, NULL | true, false, NULL | | Whether the card is affiliated with the Weiß [0] or Schwartz [1] side of the game. Note that some cards are associated with both [NULL] sides (e.g. `BWC2016/WS01EN`, Cheering Shiyoko)
series_set | varchar | Any string | [NN] | Despite sets having a unique `set_name`, they may be from the same series. Sets that share the same `series_set` value can be mixed as per the Neo Standard specification (e.g. `Fate/Zero [FZ]`, `Fate/Stay Night [FS]` and `Bakemonogatari [BM]`, `Nisemonogatari [NM]`). Refer to [the rules](https://en.ws-tcg.com/rules/deck/) for more information
total_cards | smallint | Any number less than 32767 | [NN] | The total amount of cards in the set
release_date | date | YYYY-MM-DD | [NN][UQ] |The date in which the set was released

[![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> General](#General-Columns)

### General Columns
[< Meta](#Meta) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Characters](#Characters)

This table contains common data that all cards share, regardless of its type.

Column | Data Type | Valid Values | Constraints | Description
--- | --- | --- | --- | ---
card_id | varchar | XXX/S##-### | [PK][NN][UQ] | The card's unique ID. Comprised of the set (X), Side (S), set number, and card number. Also known officially as the "Collection ID"
en_name | varchar | Any string | [NN] | The English name for the card
jp_name | varchar CHARACTER SET utf8mb4 | Any UTF-8 string | | The Japanese name for the card, if available (Section 2.1.1.3 of the comprehensive rules)
set_id | varchar | Any string | [NN] | The alphanumeric string identifying the set
card_number | varchar | Any numeric value | [NN] | The card's number within the set
card_rarity | smallint | C, U, R, RR, RRR, SR, SP, CC, CR, PR, TD, DD, RR+, XR, SSP, SEC, JJR | [NN] | The rarity of a card, with additional info from [Reddit](https://www.reddit.com/r/weissschwarz/wiki/rarity#wiki_rarity_guide)
card_type | tinyint | 0, 1, 2 | [NN] | Denotes the card's type. <br><ul><li>[0] Character</li><li>[1] Event</li><li>[2] Climax</li></ul>
card_color | tinyint | 0, 1, 2, 3, 4 | [NN] | Denotes the card's color type <br><ul><li>[0] Red</li><li>[1] Blue</li><li>[2] Green</li><li>[3] Yellow</li><li>[4] Purple</li></ul>
card_flavor | varchar | Any string | | A short excerpt, usually describing the card's illustration
card_ability | varchar | Any string | [NN] | The valid moves the card can perform
card_img | varchar | Any string | | A string denoting the string's image location

[< Meta](#Meta) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Characters](#Characters)

### Characters
[< General](#General-Columns) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Event](#Event)

This table contains data that are specific to character type cards.

Column | Data Type | Valid Values | Constraints | Description
--- | --- | --- | --- | ---
card_id | varchar | XXX/S##-### | [PK][NN][UQ] | The card's unique ID. Comprised of the set (X), Side (S), set number, and card number. Also known officially as the "Collection ID"
card_level | tinyint | 0, 1, 2, 3 | [NN] | The card's level
card_cost | tinyint | 0 .. 9 | [NN] | The cost required to play the card from hand
card_icon | tinyint | 0, 1, 2 | [NN] | None [0], Counter [1], Clock [2]
card_power | smallint | Any numeric value | [NN] | The base attack power of a card when used in battle
card_soul | tinyint | 0, 1, 2 | [NN] | The base amount of soul (clock) damage dealt during offensive battle
card_trigger | smallint | Any number, NULL | | Denotes the trigger icon on the card. <br><ul><li>[NULL] None</li><li>[0] Soul +1</li><ul>
card_trait1 | varchar | Any string | | The first trait a character may have
card_trait2 | varchar | Any string | | The second trait a character may have

[< General](#General-Columns) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Event](#Event)

### Event
[< Characters](#Characters) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Climax](#Climax)

This table contains data unique to Event cards.

Column | Data Type | Valid Values | Constraints | Description
--- | --- | --- | --- | ---
card_id | varchar | XXX/S##-### | [PK][NN][UQ] | The card's unique ID. Comprised of the set (X), Side (S), set number, and card number. Also known officially as the "Collection ID"
card_level | tinyint | 0, 1, 2, 3 | [NN] | The card's level
card_cost | tinyint | 0 .. 9 | [NN] | The cost required to play the card from hand
card_icon | tinyint | 0, 1, 2 | [NN] | None [0], Counter [1], Clock [2]
card_trigger | tinyint | Any number, NULL | | Denotes the trigger icon on the card. <br><ul><li>[NULL] None</li><ul>

[< Characters](#Characters) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Climax](#Climax)

### Climax
[< Event](#Event) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Abilities](#Abilities)

This table contains data unique to Climax cards.

Column | Data Type | Valid Values | Constraints | Description
--- | --- | --- | --- | ---
card_id | varchar | XXX/S##-### | [PK][NN][UQ] | The card's unique ID. Comprised of the set (X), Side (S), set number, and card number. Also known officially as the "Collection ID"
card_trigger | tinyint | Any number, NULL | | Denotes the trigger icon on the card. <br><ul><li>[NULL] None</li><li>[0] Soul +1</li><li>[1] Soul +2</li><li>[2] Return (Wind)</li><li>[3] Pool (Bag)</li><li>[4] Comeback (Door)</li><li>[5] Draw (Book)</li><li>[6] Shot (Burn)</li><li>[7] Treasure (Bar)</li><li>[8] Gate</li><li>[9] Standby</li><ul>

[< Event](#Event) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Abilities](#Abilities)

### Abilities
[< Climax](#Climax) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Errata](#Errata)

A table containing data more optimized for searching.

Column | Data Type | Valid Values | Constraints | Description
--- | --- | --- | --- | ---
card_id | varchar | XXX/S##-### | [PK][NN][UQ] | The card's unique ID. Comprised of the set (X), Side (S), set number, and card number. Also known officially as the "Collection ID"
ability1_text | varchar | Any String | | The text for the card's first ability
ability1_type | tinyint | Any small number | | Act [0], Auto [1], Continuous [2]
ability2_text | varchar | Any String | | The text for the card's second ability
ability2_type | tinyint | Any small number | | Act [0], Auto [1], Continuous [2]
ability3_text | varchar | Any String | | The text for the card's third ability
ability3_type | tinyint | Any small number | | Act [0], Auto [1], Continuous [2]

[< Climax](#Climax) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Errata](#Errata)

### Errata
[< Abilities](#Abilities) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Restrictions/Ban List](#RestrictionsBan-List)

This table shows changes that Bushiroad made to the cards after production/printing, as well as its original value.

Column | Data Type | Valid Values | Constraints | Description
--- | --- | --- | --- | ---
card_id | varchar | XXX/S##-### | [PK][NN][UQ] | The card's unique ID. Comprised of the set (X), Side (S), set number, and card number. Also known officially as the "Collection ID"
errata_location | varchar | The affected field | [NN] | This field describes the location as to where the errata is located. Examples include a typo in the ability, incorrect level, incorrect color, etc.
errata_description | varchar | The correction | [NN] | This field contains data about the original text that appeared on the card

[< Abilities](#Abilities) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | [> Restrictions/Ban List](#RestrictionsBan-List)

### Restrictions/Ban list
[< Errata](#Errata) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | End

Despite the EN sets mostly avoiding the ban list that the JP game uses, there are a few that are restricted. This table contains that data.

Column | Data Type | Valid Values | Constraints | Description
--- | --- | --- | --- | ---
card_id | varchar | XXX/S##-### | [PK][NN][UQ] | The card's unique ID. Comprised of the set (X), Side (S), set number, and card number. Also known officially as the "Collection ID"
restriction_type | varchar | Any string | [NN] | A description of the restriction
restriction_group_id | tinyint | Any small numeric value | [NN] | An identifier to group cards that fall into a specific restriction/ban

[< Errata](#Errata) | [![chevron-up](img/text-16px/chevron-up.svg)Return to top](#wsCards_en) | End