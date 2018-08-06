While we were busy re-inventing the wheel, we did have a look around for other systems and even took a few for a spin.

An Evaluation of Location Encoding Systems
==========================================
   :toc:
   :toc-placement: preamble
   :icons:

   == Abstract

Vast areas of the world are poorly addressed <<farvacque>>, making most modern location based services unable to function properly. Latitude and longitude can identify those locations lacking proper naming attributes, however they are hard to remember and represent a completely different location when their values are swapped, because we can not agree on (latitude,longitude) vs (longitude,latitude) same as we can't agree on almost anything with two choices, case in point driving on the left or the right side of the road.
A single value for this pair of numbers will solve this problem, and not only. It can be used as a single Post Code or Address in a place where neither exist yet, and will make storing and manipulating such information more efficient.
The rest of this document goes over some existing solutions and compares them to our system.

== How should a geolocation encoding system (geocode) look like?

Generally the requirements for a geocode are:

 * Geocodes must be as short as possible. (to be memorized, or save space when stored in a database, or just because they look better this way.) We believe we have come up with the shortest geocode possible for our use case.
 * A Geocode must preserve the location proximity information of its corresponding latitude,longitude. (To give context)
 * A place should have only one geocode. (Obviously)
 * A geocode should not cause loss of information contained in the original latitude,longitude representation.
 * A geocode should represent a point up to an acceptable error buffer. (1 meter in our case)
 * A geocode should be deterministically generated offline via a simple algorithm that can be widely adopted. 


Some implementations also work around requirements such as Codes should not contain easily confused characters or generate swearwords in any language. We do not take such requirement into serious account. Easily confused characters can be easily distinguished in the online world, and as to the swearwords - we do not care. After all, dirty is not a dirty word.


 






== Latitude and longitude or Longitude and Latitude - whichever you prefer

Latitude and longitude are signed decimal numbers with different ranges. The order in which they are used matters - if reversed, they will represent a different location (on the opposite side of the earth).

The sixth decimal place is worth up to 0.11 m: you can use this for laying out structures in detail, for designing landscapes, building roads. It should be more than good enough for tracking movements of glaciers and rivers. This can be achieved by taking painstaking measures with GPS, such as differentially corrected GPS.

The fifth decimal place is worth up to 1.1 m: it distinguish trees from each other. Accuracy to this level with commercial GPS units can only be achieved with differential correction.

For geolocation codes, a latitude,longitude pair of numbers with accuracy up to the 5th decimal place is quite sufficient.


== Geohash

Geohash codes <<geohash-site>> were designed to be used in short URLs to identify locations
<<geohash32>>. They use 32 characters in their symbol set made up of 0-9A-Z excluding
"A", "I", "L" and "O". This means that Geohash codes can include vowels (and
the digits "0" and "1" with a similar appearance to "0" and "I"). Geohash
can generate codes that include words ("DRUGGED"), almost words ("ZUR1CH")
and profanity. It also includes some easily confused characters, such as
both "8" and "B".

Geohash codes represent areas. Truncating a code reduces the precision, expanding
the area with the expanded area containing the original point.

The length of a Geohash code depends on the number of decimal places of the
coordinates. This can result in two codes, near each other, having differing
lengths and this could be confusing in a street addressing context.

Geohash uses a binary algorithm that is quite elegant, but it results in
five discontinuities (places where nearby locations have dissimilar Geohash
codes) at longitude 180, longitude 0, the equator, and at the north and
south poles. Longitude 180 and the poles are acceptable due to the low
populations but the equator and longitude 0 have multiple population centers
along them .

A single location can have more than one code, depending on the input
values, and multiple different codes can decode to the same value. For
example, "c216ne4" and "c216new" (and others) all decode to the
same coordinates (45.37 -121.7). 

== Geohash-36

Geohash-36 codes are designed for URLs and electronic storage and
communication rather than human memory and conversation <<geohash36>>.

Geohash-36 does not include vowels but does include both lower- and
upper-case versions of some letters ("b" and "B"). It also includes
characters that can be easily confused ("6" and "b", "8" and "B").

Geohash-36 is based on a 6x6 grid where each cell is identified by a
character. This causes codes over a boundary to be dissimilar even though
they may be neighbours:

.9x, g2, g7 and G2 code locations compared
image::https://github.com/google/open-location-code/blob/master/docs/images/geohash36_grid.png[width=412,height=407,align="center"]

With just two levels, we can see that the cell "g2" (red, upper left of the
cell marked g) is next to the cell 9X, but further from g7 (which is next to
G2). Using real Geohash-36 codes, "bdg345476Q" is next to "bdbtTVTXWB" but
several kilometers from "bdg3Hhg4Xd".

Geohash-36 codes may be one character shorter than full Open Location Codes
for similar accuracies.

The Geohash-36 definition includes an optional altitude specification, and
an optional checksum, neither of which are provided by Open Location Code.

== MapCode

MapCodes can be defined globally or within a containing territory
<<mapcode>>. The global codes are a similar length to Open Location Codes,
but codes defined within a territory are shorter than full Open Location
Codes, and a similar length to short Open Location Codes.

To decode the identifiers, a data file needs to be maintained and
distributed. The identifiers are mostly ISO-3166 codes for the territory
names which can lead to issues in disputed areas. Not all territory names
are unique and the recommendation is to use a country-state (e.g., "US-AL")
identifier in these cases.

MapCode codes represent points and cannot be truncated (although the
territory identifier may be omitted within the territory). This can get
codes as short as four characters, something Open Location Code can do but
only within very small areas.

A single location can have multiple different codes. For example, Schiphol
Airport in Amsterdam has the code (without a territory identifier)
"VHWK5.G7YB", and codes (with territory identifiers) "NLD 8G.262", "NLD
DCC.J5H", and "NLD N3V5.4PZ".

MapCode supports a variety of different character sets, e.g., Hindi,
Cyrillic, Greek. This increases usability in non-latin countries but causes
challenges distinguishing visually similar codes such as "HH.HH" from the
cyrillic "НН.НН". Open Location Code currently only supports a Latin
character set.

== Open Post Code

Open Post Codes <<openpostcode-site>> can be defined globally or within a containing country
<<openpostcode>>. The global codes are a similar length to Open Location
Codes, but codes defined within a country are shorter than full Open
Location Codes, and a similar length to short Open Location Codes.

Four countries are defined: Ireland, Hong Kong, Yemen and India. 

Every location on the planet has a global code. Locations within the
countries where Open Post Code has been defined also have a local code.
These codes are completely dissimilar. For example, the global code
"942G85NLMX" is the same place as the Ireland code "JKQQQXPG". If a global
code is mistakenly entered as a country code, it will be valid but decode to
a different location, and vice versa. The area and aspect ratio of a global
code is not the same as the local code for the same coordinates, or a local
code in another country, since it is a result of the aspect ratio used to
enclose the country.

Open Post Codes decode to an area, and when truncated, expand the area. Open
Post Codes can be truncated a single character at a time.

Open Post Codes use a 5x5 grid, meaning that two different codes may be
closer together than two highly similar codes:

.8x, H2, H6 and J2 code locations compared
image::https://github.com/google/open-location-code/blob/master/docs/images/openpostcode_grid.png[width=404,height=399,align="center"]

With just two levels , we can see that the cell "H2" (red, upper left of the
cell marked "H") is next to the cell "8X", but comparatively far from "H6"
(which is next to "J2").

Using Open Post Codes for Ireland, "KFLLLRFT" is the house next to
"JKQQQXPG", but the more similar code "KFPLPX24" is a couple of kilometers
away.

Open Post Codes have an optional checksum that can be used to distinguish
the country a code was generated for.

== Natural Area Code

Natural Area Code <<nac-site>> is a proprietary system that requires licenses to use
<<naclicense>>. The codes are made up of up to three parts, the first
provides the latitude, the second the longitude and an optional third part
the altitude as the arctangent of the altitude relative to the Earth's
radius in a suffix to a code <<nac>>.

Natural Area Codes do not support truncating. Although shorter codes
represent larger areas, they do not necessarily share a prefix with the
codes inside them. For example, "J3 RQ" covers the city of Berlin, Germany,
and contains the code "J39NL RQLLB".

The whitespace in the code is significant and removing it results in an
invalid code (since it cannot be split into latitude and longitude). The
codes do not include vowels, but do include "0" and "1" as well as
characters that are easily confused ("8" and "B").

Natural Area Codes have a discontinuity at longitude 180 and at the poles.

== Maidenhead Locator System (MLS)

Maidenhead Locator System codes explicitly represent areas, and can be
truncated in a similar way to Open Location Codes. The accuracy and length
of the codes is similar, but Maidenhead Locator System codes include vowels
and so the generated codes include words <<mls>>.

Maidenhead Locator System codes are based on an interleaving of latitude and
longitude, and so are truncatable, and nearby locations have similar codes.
It is only formally defined to a length of 8 characters.

== Web-based services

There are a variety of web-based services that have recently been created,
such as link:http://www.mydoorhandle.com[MyDoorHandle],
link:http://www.what3words.com[What3Words] and link:http://www.zip.pr[Zippr].

These sites provide a code that when entered on their site or used in a URL
brings up a web page displaying the location. That much is similar to e.g.,
Geohash, but in contrast to Geohash, codes for a place may not exist until
someone applies for them. Codes usually represent a point.

The codes may be pseudo-randomly generated and so nearby places may have
completely different codes. It may be possible for multiple people to apply
for codes for the same location and for different codes to be generated.

What3words codes use three words to represent 3x3 meter squares. Codes have
been assigned for all locations on the earth using a proprietary algorithm.
Single words can be purchased ("OneWord"). In late 2014 an offline SDK was
announced, although this does not support purchased OneWords.

Making a mistake with a code may simply display somewhere else - for
example, on What3Words, "banana rabbit monkey" is a location in Argentina,
"banana monkey rabbit" is in Russia.

Some services charge money either for granting a code, for resolving codes
or for allowing users to select their own short code.

These systems do not work offline and have a single provider. They appear to
be more targeted towards being business directories, hosting additional
information such as contact details, photos etc in addition to the location.

== Plus Codes

Plus Codes (also known as Open Location Codes) are a product of Google engineers <<plcg>> who love the use of the plus sign in inventions that will be hopefully more popular than Google+Plus.

Plus Codes are 10 to 11 characters long for a grid accuracy of 14x14 meters. Or 12-14 characters long for higher accuracy of 3x3 meters.
They can be shortened by appending the city name next to the code (within 50km of the place), in which case the code becomes 7 characters long plus the length of the city name for the total length of the plus code.
 
They claim plus codes to be easy to memorize due to the break in the code provided by the plus sign, eg: 42852FW2+RG or 
852FW2+RG Chatham Islands, New Zealand for  (-43.95296,-176.54867). They also use a 20 letter alphabet avoiding easily confused letters/numbers and letters that could spell out swear words (Thou can't swear on a Google Map!).

Overall it is a good system, but at 11 digits with 14x14 meter accuracy it does leave some big gaps. While it might be good for identifying football fields and large houses, it might get tricky to telling tiny shacks in the slums from each other.

After all, such location encoding systems are most useful in the developing world, where most dwellings have less than 14 meters of space between them.

Plus codes do address this issue by adding a few more digits to the code, but then the code looses some of its easy to remember attributes.


Another issue they also point out is with the non-contiguous character set they use. Manually comparing codes is difficult, as one has to remember whether there are characters between 9 and C in order to tell if 8FV9 is next to 8FVC

The nice thing about plus codes is that they can be encoded and decoded offline and their algorithm is in the public domain.


[bibliography]
== References

- [[[farvacque]]] Farvacque-Vitkovic C, Godin L, Leroux H, Verdet F, Chavez
R 2005. Street Addressing and the Management of Cities, World Bank, 2005

- [[[etrex]]] "One of the most popular of the Garmin handheld GPS
receivers, the compact eTrex series, was introduced in 2000". In Wikipedia.

- [[[garmin]]] Retrieved October 15 2014 from http://en.wikipedia.org/wiki/Garmin

- [[[geohash32]]] In Wikipedia. Retrieved October 15 2014 from http://en.wikipedia.org/wiki/Geohash

- [[[geohash-site]]] http://geohash.org/ Retrieved October 15 2014.

- [[[geohash36]]] In Wikipedia. Retrieved October 15 2014 from http://en.wikipedia.org/wiki/Geohash-36

- [[[mapcode]]] http://www.mapcode.com/ Retrieved October 15 2014.

- [[[openpostcode]]] In Wikipedia. Retrieved October 15 2014 from http://en.wikipedia.org/wiki/Postal_addresses_in_the_Republic_of_Ireland

- [[openpostcode-site]] http://www.openpostcode.org/ Retrieved October 15 2014.

- [[[naclicense]]] Legal and Licensing Retrieved October 15 2014 from http://www.nacgeo.com/nacsite/licensing/

- [[[nac]]] The Natural Area Coding System Retrieved October 15 2014 from http://www.nacgeo.com/nacsite/documents/nac.asp

- [[nac-site]] http://nacgeo.com Retrieved October 15 2014.

- [[[mls]]] In Wikipedia. Retrieved October 15 2014 from http://en.wikipedia.org/wiki/Maidenhead_Locator_System

- [[[plc]]] Plus Codes from http://plus.codes

- [[[plcg]]] Google Maps silently rolls out plus codes, a new addressing system from https://www.geospatialworld.net/blogs/google-maps-plus-codes-addressing-system/
