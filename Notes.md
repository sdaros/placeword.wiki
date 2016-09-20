- It would take an intern approximately 2 months to check every noun in the wordlist (with ~17.000 Nouns) if he works at for 2 hours every day.

- domain name should be `placeword.li` the "li" stands for "libre". A link could look like this:

```
 plwd.li/highroad-handles-pilaf-titania

```

- We will have to perform sentiment analysis on word pairings; it could look something like this:

| Pairing                     | wordpairing                       | sentiment |
| --------------------------- | --------------------------------- | --------- |
| N12000-V03001-A00901-N00991 | earhole-pities-sunspot-foreyard   | okay      |
| N13029-V01423-A00192-N01920 | unguis-throned-entailer-glamor    | okay      |
| N10234-V03451-A00323-N10392 | rioter-sniggled-knuckles-chicklet | bad       |

- By looking at the last word, we should be able to determine the relative position of two word pairings, that is, an alphabetically "higher" word-pairing should be located more to the east.

| Pairing                     | wordpairing                       | location   |
| --------------------------- | --------------------------------- | ---------- |
| N12000-V03001-A00901-N00991 | earhole-pities-sunspot-foreyard   | current_loc|
| N12000-V03001-A00901-N00980 | earhole-pities-sunspot-fairplay   | more west  |

## Usage

Usage could look something like this:

1. `earhole-`
   - (N12000)-
   - verb, adjective and noun at the end are ommitted. The hyphen at the end indicates that we are talking about the first noun.
   - This means that `earhole-` represents a ~110km square or, for example, 51°N by 11°E.

2. `earhole-pities-`
   - (N12000-V03001)-
   - adjective and noun are ommitted.
   - `earhole-pities-` represents a ~1800m square, or 51°12'N by 11°29'E.

3. `earhole-pities-sunspot-`
   - represents a ~30m square, or 51°12'24"N by 11°29'13"E.

4. `-foreyard`
   - -(N00991)
   - the noun, verb and adjective at the beginning are omitted. The hyphen at the beginning says we are referring to the last noun.
   - `-foreyard` represents a ~3m square that is relative to the user's current location.

5. `-sunspot-foreyard`
   - -(A0091-N00991)
   - The noun and verb at the beginning are omitted.
   - `-sunspot-foreyard` represents a ~30m square that is relative to the user's current location.
