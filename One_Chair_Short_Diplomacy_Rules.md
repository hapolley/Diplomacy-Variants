> **License Notice:** These rules are licensed under the Diplomacy-Variants Rules License (see the [LICENSE](LICENSE) file). You may use them to run a game by linking to this repository or downloading the official zip. Publishing the full rules requires prior receipt by email or mail from Hugh Polley. Commercial use requires permission. The credit section must remain unchanged.

---

# One Chair Short Diplomacy

**Created by Hugh Polley, 2012**  
Playtested on Nov. 7, 2015, at Stratagem. First winner: James Istvanffy.

## 1. Introduction

One Chair Short is a way to play Diplomacy when a full slate of seven players isn't available. It also helps new players learn the game, because every player gets to play more than one country.

Every two years, each player hands over their current country and takes another one further along the Country Control Bar. Because there are fewer than seven players, at least one country is always neutral, and players can bid to move its units (see section 5).

## 2. Setup

The neutral countries at the start are chosen from the Central Powers: Germany, Austria and Italy.

- **6 players:** one of Germany, Austria or Italy is neutral.
- **5 players:** two of Germany, Austria or Italy are neutral.
- **4 players:** Germany, Austria and Italy are all neutral.

The players take the remaining countries.

## 3. Changing Countries

### 3.1 The Country Control Bar

The countries are listed in this fixed alfa order, which wraps around from the end back to the start:

**A E F G I R T**  
*(Austria, England, France, Germany, Italy, Russia, Turkey)*

### 3.2 Eliminated countries

Countries with no supply centers left are removed from the bar.  
So if England has no supply centers, the bar would now be:

**A F G I R T**

If you were Turkey, your next country would be France instead of England.  
The former Russian player is now the Austrian player.

### 3.3 Regular shift

After each Winter adjustment of an even-numbered year (1902, 1904, 1906, ...), every player moves two places to the right on the bar. Neutral countries are skipped over like any other country. Any country without a player is neutral for the next two years.

### 3.4 Voluntary trades

Players may agree to trade countries in the Summer season (the retreat phase after Spring) of each odd-numbered year (1901, 1903, 1905, ...), one year before the next shift. Nobody may trade for a country that has no units.

### 3.5 The short chair

If the country you're playing is eliminated while you're playing it, you're on the short chair and out of the game.

## 4. Rotation Chart (no eliminations)

With no eliminations, each starting country rotates through all seven countries over fourteen years:

| Starting | 01-02 | 03-04 | 05-06 | 07-08 | 09-10 | 11-12 | 13-14 |
|----------|-------|-------|-------|-------|-------|-------|-------|
| Austria  | A     | F     | I     | T     | E     | G     | R     |
| England  | E     | G     | R     | A     | F     | I     | T     |
| France   | F     | I     | T     | E     | G     | R     | A     |
| Germany  | G     | R     | A     | F     | I     | T     | E     |
| Italy    | I     | T     | E     | G     | R     | A     | F     |
| Russia   | R     | A     | F     | I     | T     | E     | G     |
| Turkey   | T     | E     | G     | R     | A     | F     | I     |

## 5. Neutral Units: Engineer Civil Disorder Bidding (optional)

### The Neutral Country

A non-playing Madman Neutral country is considered to control all SC's not owned by the playing countries.  
This country cannot build units, but its SCs can maintain units already in existence.  
The computer will retreat Neutral units and units with no retreat orders according to a formula I no longer remember.

### Bidding for Neutral Unit Orders

In Spring and Fall, a player may mortgage their own unit orders to submit an order for a Neutral unit instead.

For each Neutral unit, if a specific order receives more bids than every other possible order for that unit, it wins the bid. Winning bid orders are executed, and all units mortgaged for the winning order are placed in Civil Disorder (CD) for that turn.

Units mortgaged for losing bids execute their mortgage orders as written.

**Notation example:**

```
Austria: CD A Bud-Gal FOR A Mos-Gal, CD A Vie S Bud-Gal FOR A Mos-Gal
Germany: CD A Ber-Sil FOR A Mos-War
```

Austria mortgages two orders for Mos-Gal, Germany one order for Mos-Sil. Thus Austria's bid is larger and wins. A Bud, A Vie are placed in Civil Disorder; Russia's A Mos is ordered to Gal, German order Ber is ordered to Sil.

## 6. Control Bar Tracking Sheet

At each shift, cross out eliminated countries and mark each player's new country.

```
W1902  A E F G I R T A E F G I R T
W1904  A E F G I R T A E F G I R T
W1906  A E F G I R T A E F G I R T
W1908  A E F G I R T A E F G I R T
W1910  A E F G I R T A E F G I R T
W1912  A E F G I R T A E F G I R T
W1914  A E F G I R T A E F G I R T
```

## 7. Player Rating Form (determines the winner)

This form tracks each player, not each country: every year, write the supply center count of whatever country that player held. The player with the highest Rating wins. N6 and N7 record the supply centers of the neutral countries. The Index rows can be ignored.

**[Vertical Index]** (SUM(Country SC squared)+Neutral SC)/(#years+players left)  
**[Horizontal Player Rating]** [SUM(Yearly PLAYER SC)+1]/#years

| Player | Year | [ 0] | [ 1] | [ 2] | [ 3] | [ 4] | [ 5] | [ 6] | [ 7] | [ 8] | [ 9] | Rating |
|--------|------|------|------|------|------|------|------|------|------|------|------|--------|
| P1:    |      | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [    ] |
| P2:    |      | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [    ] |
| P3:    |      | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [    ] |
| P4:    |      | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [    ] |
| P5:    |      | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [    ] |
| N6:    |      | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [    ] |
| N7:    |      | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [    ] |
| Neutral|      | [12] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] |        |
| Index  |      | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] | [  ] |        |
