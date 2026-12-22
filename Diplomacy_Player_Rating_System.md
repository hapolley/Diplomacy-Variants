> **License Notice:** These rules are licensed under the Diplomacy-Variants Rules License (see the [LICENSE](LICENSE) file). You may use them to run a game by linking to this repository or downloading the official zip. Publishing the full rules requires prior receipt by email or mail from Hugh Polley. Commercial use requires permission. The credit section must remain unchanged.

---

# Diplomacy Player Rating System

Many player rating systems have been devised over the years. Most fail either as long-term skill rating systems or as accurate measures of a player’s current skill.

A game index tracking system has been in use for some time. It uses the number of supply centers (SC) each country holds in each year to create a chart with an escalating index. The index rises or falls as countries’ supply centers change over the course of the game.

## Vertical Index (Game Index)

The Vertical Index for a game is calculated as:

\[
\text{Vertical Index} = \frac{\sum (\text{Country SC}^2) + \text{Neutral SC}}{\#\text{years} + \text{players left}}
\]

This produces a rising index that reflects the concentration of power as the game progresses.

## Horizontal Player Game Rating

A Horizontal Player game rating system has been added. It reflects how each player performed relative to their rivals in a single game.

The Horizontal Player Rating for a country/player in a game is:

\[
\text{Horizontal Player Rating} = \frac{\sum (\text{Yearly Player SC}) + 1}{\#\text{years}}
\]

## Overall Player Rating (Algebraic)

The Horizontal ratings from individual games can be combined into an overall player rating using the following algebraic method:

\[
\text{Player Rating} = \frac{ \text{SUM(last 1 to 3 game ratings)} + \text{SUM(best 1 to 5 game ratings)} }{3}
\]

### Examples

- A player with 8 games rated: 3, 4, 5, 3, 2, 13, 10, 2  
  Last 3: 3 + 4 + 5 = 12  
  Best 5: 13 + 10 + 5 + 4 + 3 = 35  
  Rating: (12 + 35) / 3 = 47 / 3 ≈ **15%**

- A player with only 1 game rated 4:  
  (4 + 4) / 3 = 8 / 3 ≈ **2%**

- A player with 3 games rated 3, 4, 10:  
  (3 + 4 + 10) + (3 + 4 + 10) = 34 / 3 ≈ **11%**

## Example from Game 2002E – The Acheson Cup

Russia (Eric Young) wins the last game of *The Acheson Cup* by reaching 19 Supply Centers in Winter 1909. A hard-fought, well-played game against veteran players.

### Supply Center Chart and Ratings

| Country   | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | Rating |
|-----------|----|----|----|----|----|----|----|----|----|----|--------|
| Austria   | 3  | 5  | 3  | 2  | 2  | 2  | 2  | 1  | 0  | 0  | 3      |
| England   | 3  | 4  | 4  | 4  | 3  | 2  | 1  | 0  | 0  | 0  | 3      |
| France    | 3  | 5  | 5  | 6  | 6  | 6  | 6  | 5  | 2  | 0  | 5      |
| Germany   | 3  | 5  | 5  | 3  | 3  | 1  | 1  | 0  | 0  | 0  | 3      |
| Italy     | 3  | 3  | 4  | 5  | 3  | 2  | 0  | 0  | 0  | 0  | 2      |
| Russia    | 4  | 5  | 7  | 8  | 10 | 13 | 13 | 15 | 17 | 19 | 13     |
| Turkey    | 3  | 4  | 5  | 5  | 7  | 8  | 11 | 13 | 15 | 15 | 10     |
| Neutral   | 12 | 3  | 1  | 1  | 0  | 0  | 0  | 0  | 0  | 0  | 2      |
| **Index** | 20 | 29 | 28 | 26 | 27 | 31 | 37 | 52 | 65 | 73 |        |

**Notes:**
- Neutral Rating: 2 = (17 + 1) / 9
- Russia (Eric Young) ends with 19 SC and a Horizontal Rating of 13.
- Turkey finishes with a Horizontal Rating of 10.

---

*This system provides both a per-game performance measure (Horizontal Rating) and a multi-game overall skill estimate (algebraic combination of recent and best results).*
