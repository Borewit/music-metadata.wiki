Describes how music-metadata maps various meta-data standards to a common tag structure. This allows to read meta-data informations disregarding of the underlying audio format.

|Tag|Multiple|Description|Vorbis|ID3v1.1|ID3v2.2|ID3v2.4|APEv2|ASF|iTunes MP4|
|--|--|--|--|--|--|--|--|--|--|
|title|single|Track title|✔|✔|✔|✔|✔|✔|✔|
|artist|single|[Track artist name(s)](http://musicbrainz.org/doc/Track_Artist)|✔|✔|✔|✔|✔|✔|✔|
|artists|multiple|[Track artist sort name](http://musicbrainz.org/doc/Track_Artist)|✔|-|-|✔|✔|✔|✔|
|artistsort|single|Track Artist Sort Name|✔|-|-|✔|✔|✔|✔|
|albumartist|single|[Release artist](http://musicbrainz.org/doc/Release_Artist)|✔|-|✔|✔|✔|✔|✔|
|albumartistsort|single|[Release Artist's Sort Name](http://musicbrainz.org/doc/Style/Artist/Sort_Name)|✔|-|-|✔|✔|✔|✔|
|releasestatus|single|[Release Status](http://musicbrainz.org/doc/Release_Status)|✔|-|-|✔|✔|✔|✔|
|releasetype|multiple|[Release Group Type](http://musicbrainz.org/doc/Release_Group/Type)|✔|-|-|✔|✔|✔|✔|
|album|single||✔|✔|✔|✔|✔|✔|✔|
|asin|single|[ASIN](http://musicbrainz.org/doc/ASIN)|✔|-|-|✔|✔|✔|✔|
|language|single|[Work lyric language as per ISO 639-3](http://www.sil.org/iso639-3)|✔|-|✔|✔|✔|✔|✔|
|script|single|[Release Script](http://musicbrainz.org/doc/Release_Language#Language_and_script)|✔|-|-|✔|✔|✔|✔|
|releasecountry|single|[Release Country](http://musicbrainz.org/doc/Release_Country)|✔|-|-|✔|✔|✔|✔|
|date|single|[Release Date](http://musicbrainz.org/doc/Release_Date)|✔|-|-|✔|✔|✔|✔|
|originaldate|single|[Original Release Date (YYYY-MM-DD) of the earliest release in the Release Group](http://musicbrainz.org/doc/Release_Date)|✔|-|✔|✔|✔|✔|✔|
|catalognumber|single|[Release Catalog Number(s)](http://musicbrainz.org/doc/Catalog_Number)|✔|-|-|✔|✔|✔|✔|
|label|single|[Release Label Name(s)](http://musicbrainz.org/doc/Label_Name)|✔|-|✔|✔|✔|✔|✔|
|barcode|single|[Release Barcode](http://musicbrainz.org/doc/Barcode)|✔|-|-|✔|✔|✔|✔|
|media|single|[Release Format](http://musicbrainz.org/doc/Release_Format)|✔|-|-|✔|✔|✔|✔|
|disk|single|[Disc Number of the disc in this release that this track is on](http://musicbrainz.org/doc/Disc_Number)|✔|-|✔|✔|✔|✔|✔|
|totaldiscs|single|Total number of discs in this release|✔|-|-|-|-|-|-|
|discsubtitle|single|[The Media Title given to a specific disc.](http://musicbrainz.org/doc/Release_Status#Title_2)|✔|-|-|✔|✔|✔|✔|
|track|single|	Track number on the disc|✔|✔|✔|✔|✔|✔|✔|
|totaltracks|single|Total tracks on this disc|✔|-|-|-|-|-|-|
|isrc|single|[ISRC](http://musicbrainz.org/doc/ISRC)|✔|-|-|✔|✔|✔|✔|
|compilation|single||✔|-|-|✔|✔|✔|✔|
|musicbrainz_trackid|single|[Recording MusicBrainz Identifier](http://musicbrainz.org/doc/MusicBrainz_Identifier)|✔|-|-|✔|✔|✔|✔|
|musicbrainz_recordingid|single|Release Track MusicBrainz Identifier|✔|-|-|✔|✔|✔|✔|
|musicbrainz_artistid|multiple|[Track Artist's MusicBrainz Identifier](http://musicbrainz.org/doc/MusicBrainz_Identifier)|✔|-|-|✔|✔|✔|✔|
|musicbrainz_albumid|single|[Release MusicBrainz Identifier](http://musicbrainz.org/doc/MusicBrainz_Identifier)|✔|-|-|✔|✔|✔|✔|
|musicbrainz_albumartistid|multiple|[Release Artist's MusicBrainz Identifier](http://musicbrainz.org/doc/MusicBrainz_Identifier)|✔|-|-|✔|✔|✔|✔|
|musicbrainz_discid|single|[Disc ID if album added using CD Lookup](http://musicbrainz.org/doc/Disc_ID)|✔|-|-|✔|✔|✔|✔|
|work|single|[Work Name](http://musicbrainz.org/doc/Work)|✔|-|✔|-|✔|✔|-|
|writer|multiple|[Writer](http://musicbrainz.org/relationship/a255bca1-b157-4518-9108-7b147dc3fc68)|✔|-|-|✔|✔|-|-|
|composer|multiple|[Composer](http://musicbrainz.org/relationship/d59d99ea-23d4-4a80-b066-edca32ee158f)|✔|-|✔|✔|✔|✔|✔|
|conductor|multiple|Conductor|✔|-|✔|✔|✔|✔|✔|
|performer:instrument|multiple|Performer|-|-|-|-|-|-|-|
|arranger|multiple|[Arranger](http://musicbrainz.org/doc/index.php?title=Arranger_Relationship_Type&action=edit&redlink=1)|✔|-|-|✔|✔|-|-|
|lyricist|multiple|[Lyricist](http://musicbrainz.org/relationship/3e48faba-ec01-47fd-8e89-30e81161661c)|✔|-|✔|✔|✔|✔|✔|
|remixer|multiple|[Remixer](http://musicbrainz.org/doc/index.php?title=Remixer_Relationship_Type&action=edit&redlink=1)|✔|-|-|✔|✔|✔|✔|
|producer|multiple|[Producer](http://musicbrainz.org/doc/index.php?title=Producer_Relationship_Type&action=edit&redlink=1)|✔|-|-|✔|✔|✔|✔|
|engineer|multiple|[Engineer](http://musicbrainz.org/doc/index.php?title=Engineer_Relationship_Type&action=edit&redlink=1)|✔|-|-|✔|✔|✔|✔|
|mixer|multiple|Mixed by|✔|-|-|✔|✔|✔|✔|
|djmixer|multiple|[Mix-DJ](http://musicbrainz.org/doc/index.php?title=Mix-DJ_Relationship_Type&action=edit&redlink=1)|✔|-|-|✔|✔|✔|✔|
|license|single|License|✔|-|✔|✔|✔|✔|✔|
|genre|multiple|Pseudo-genre based on folksonomy tags|✔|✔|✔|✔|✔|✔|✔|
|year|single||-|✔|✔|✔|-|-|-|
|originalyear|single||✔|-|-|✔|✔|✔|✔|
|comment|multiple||✔|✔|✔|✔|✔|✔|✔|
|picture|multiple||✔|-|✔|✔|✔|✔|✔|
|lyrics|multiple||✔|-|-|✔|✔|✔|✔|
|albumsort|single||✔|-|-|✔|✔|✔|✔|
|titlesort|single||✔|-|-|✔|✔|✔|✔|
|composersort|multiple||✔|-|-|✔|✔|✔|✔|
|grouping|single||✔|-|✔|✔|✔|✔|✔|
|subtitle|single||✔|-|✔|✔|✔|✔|✔|
|_rating|single||✔|-|-|✔|-|✔|-|
|bpm|single||✔|-|-|✔|✔|✔|✔|
|mood|single||✔|-|-|✔|✔|✔|✔|
|show|single||-|-|-|-|-|-|✔|
|showsort|single||-|-|-|-|-|-|✔|
|podcast|single||-|-|-|-|-|-|✔|
|podcasturl|single||-|-|-|-|-|-|✔|
|copyright|single||✔|-|✔|✔|✔|✔|✔|
|encodedby|single||✔|-|✔|✔|✔|✔|✔|
|encodersettings|single||✔|-|✔|✔|✔|✔|-|
|gapless|single||-|-|-|-|-|-|✔|
|musicbrainz_releasegroupid|single||✔|-|-|✔|✔|✔|✔|
|musicbrainz_workid|single||✔|-|-|✔|✔|✔|✔|
|musicbrainz_trmid|single||✔|-|-|✔|✔|✔|✔|
|acoustid_id|single||✔|-|-|✔|✔|✔|✔|
|acoustid_fingerprint|single||✔|-|-|✔|✔|✔|✔|
|musicip_puid|single||✔|-|-|✔|✔|✔|✔|
|musicip_fingerprint|single||-|-|-|✔|-|-|✔|
|website|single||✔|-|✔|✔|✔|✔|-|
|averageLevel|single||-|-|-|✔|-|-|-|
|peakLevel|single||-|-|-|✔|-|-|-|
|notes|multiple||✔|-|-|-|-|-|-|
|key|single||-|-|-|✔|-|✔|-|
|originalalbum|single||-|-|-|✔|-|-|-|
|originalartist|single||-|-|-|✔|-|-|-|