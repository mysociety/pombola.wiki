# Slugs

## What are they?

A "slug" is a geeky term for the identifier used in the urls for people, places, organisations etc.

The slug field only accepts a very limited range of characters: a to z, 0 to 9 and '-'. It must also be unique for each entry in the system.

The reason is that this slug is used in the urls - for example:

 http://mzalendo.mysociety.org/person/alfred-khangati/

using other characters in the url would lead to those characters being escaped which is ugly and hard to type in by hand. For example putting the apostrophe into "Alfred Khang'ati" would lead to this url:

 http://mzalendo.mysociety.org/person/alfred-khang%27ati/

(the %27 is the URL escaped apostrophe).

## How do I create one?

Usually the slug will be created for you when you enter other details in the admin system. Sometimes though you may need to edit one by hand.

I suggest the following:

* upper case letters become lowercase
* apostrophes get stripped out so "Khang'ati" becomes "khangati"
* accented characters become normal characters: "Léon" becomes "leon"
* other characters are handled in a similar way: "æ" becomes "ae"
* sometimes it may be worth adding some dashes: eg "MacDonald" may be better as "mac-donald" rather than "macdonald". 

The aim should be to make the slug readable and guessable whilst still being as close to the original name as possible.

For people we don't use the middle name as that makes the slug too long, although it can be used if needed to distinguish two people with the same first and last names (slugs must be unique).



