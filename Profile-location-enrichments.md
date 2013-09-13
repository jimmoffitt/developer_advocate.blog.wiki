Where did that tweet come from?  Sometimes geographic metadata really matters.

The “Tweeting in the Rain” blog series discussed looking for a Twitter “signal” around local rain gauges. When attempting to correlate rain gauge data to Twitter communications, determining where the tweet came from matters. Part 2 of that series focused on a flood in Louisville, KY on August 4-5, 2009.  During that 48-hour period there were approximately 30,000,000 tweets from around the world.  By filtering with domain-specific keywords, we ended up with around 450,000 rain, flood,  and weather related tweets. Our next challenge was to determine which of these were from the Louisville, KY area.

There are generally three methods for geo-referencing Twitter data:

* Activity Location: tweets that are geo-tagged by the user.
 Specific location or a Twitter Place
* Profile Location: parsing the Twitter Account Profile location provided by the user.
“I live in Louisville, home of the Derby!”
* Mentioned Location: parsing the tweet message for geographic location.
“I’m in Louisville and it is raining cats and dogs”

Having a tweet explicitly tied to a specific location or a Twitter Place is extremely useful for any geographic analysis. However, the percentage of tweets with an Activity Location is less than 2%.  Across the ten events we looked into, here is how the geo-referencing was attempted:

* User account profile: 82%
* Tweet text: 17%
* Tweet geo-tagging: 1% 
