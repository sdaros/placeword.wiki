# Model 

We use the following model to guide our design process:

 ![Design Rationale](https://upload.wikimedia.org/wikipedia/commons/7/70/Decision_Based_Design_Structure.jpg)

# Design Rationale

## Comparison with other Location Encoding Systems

The team at Gooogle that put together [Open Location Code](http://openlocationcode.com) have an excellent breakdrown of various location encoding systems in use today on their [github page](https://github.com/google/open-location-code/blob/master/docs/comparison.adoc). I have added a few newer implementations that I have stumbled across to their list here.

| Name | Example |
|------|----------|
| GPS | 20°06'33.5"N 79°18'58.3"E
| Geohash | tg86kuu31q2f
| Mapcode | NQBHM.YKSF
| What3Words | adaptable.obstinately.bigwig
| What3F***s | TODO:
| XAddress | 1031 LOVED WORKS - Maharashtra, India
| Openlocationcode | 7JGX4858+PF

Examples come from this [link](https://hackernoon.com/an-algorithm-that-can-give-an-instant-solution-to-7-billion-people-60bf628205a2) and the XAdress github page.


## Assumptions

- What if I'm giving the address over the phone?

- User knows how to use a map to a very high degree of precision

- GPS is accurate enough, both on initial assignment of the GPS point (using smartphone) and when someone is later using placeword to find the original coordinates (using smartphone) 

- TODO:

## Desired Attributes ([Expert Opinion](https://github.com/google/open-location-code/blob/master/docs/comparison.adoc#desired-attributes) and annotated with the discussion on [Hacker News](https://news.ycombinator.com/item?id=12260958))

- Codes should be short enough that they can be memorised

- A code should be sufficient on it’s own, not requiring additional information such as country name

- To prevent confusion, a place should have only one code

- Codes should not include easily confused characters (e.g., 0 and O, 8 and B etc)

- Codes should not include profanity, or preferably, any words in any language

  - Our codes will however form grammatically correct sentences. We will be removing swear words and other profanity, but it might also have to do some sentiment analysis on 

- It should be possible to look at two codes and tell if they are close together and even the direction (North, East, South, West). This will help people find their way and make the codes more usable;

- Codes should represent an area, not a point, where the size of the area is variable

- Shortening a code should represent a larger area that contains the original location. A side affect of this is that nearby codes will have a common prefix;

- The code for a place should be deterministically generated, not requiring any setup or application

- Codes should be able to be generated and decoded offline. Mobile data networks may not be ubiquitous or cheap

- Codes should not depend on any one provider, so that there is no risk that they will stop working if one company goes out of business

- The algorithm should be published publicly and be free to use.

- Codes should be resilient. If the user make a tiny mistake in my address, there should be enough redundant data to help fix the problem. A misspelt word should still allow you to figure out the actual position.

## Requirements

1. Maximum Precision to 1852x1852 meter grid with **two** words.
1. Maximum Precision to 3x3 meter grid with **four** words.

# Ideas

- wordlist could be sorted alphabetically and lat. x long. table stores the indices.
- TODO: read XAddress's decoding scheme, since it is designed to be independent of the word list changing. 