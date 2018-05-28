sync-engine
===========

This document describes the technical design of the sync engine. The sync engine
is responsible for keeping the index served by the GraphQL resolver outlined in
[schema] in sync with the user's audio collection.

A user's audio collection is a set of audio files of supported file formats.
These files could be stored anywhere (S3), but we will outline a sync engine
which handles files from a folder on a file system. The file based sync engine,
will be referred to as the sync engine from this point forward.

Supported Containers
--------------------

The following containers are supported by forte. These are the only containers
forte is able to index.

* MP4
* OGG
* MP3
* FLAC

Supported Image Formats
-----------------------

The following image formats are understood by forte. They may be found in tags
or in the directory of the track.

* PNG
* JPG

Starting Syncing
----------------

Syncing will be triggered manually. A set of new items is provided to the sync
engine to add to the index. It is assumed music is well tagged. Tagging music is
handled well by programs like [lltag], [beets] and [picard]. The files provided
to the sync engine MUST be treated as read-only. The sync engine MUST not change
the input (folders or files) in any way. Importing the same files multiple times
is a no-op.

The sync engine is configured with the path to a directory on the local machine
to watch. When a change is detected (either by diffing against last known state
or by setting watches), the changed songs are updated


Updates
-------

Once a file is imported, it is assumed that the file will never change. Updates 
are a bit difficult to implement. We'll figure out a better way to handle this
later.

Removals
--------

If a file is deleted from disk, but a reference to it is still in the database.
it should be removed. Syncing only adds new files. Like updates, we'll figure
this out later.

Normalization
-------------

After a track which doesn't exist in the index has been found, its tags are
normalized using the following rules. Most normalization is handled by [taglib].

The row headers indicate the container format and the column headers indicate
the normalized field name. The value at the intersection is the descriptor for
where the field can be found for the tag format.

For reference, here are links to the tag format specifications for tag formats we are supporting:
* [OGG][vorbis-metadata]
* [MP3][mp3-metadata]
* [MP4][mp4-metadata]

[FLAC isn't specified because it can use OGG Vorbis or ID3 tags for metadata.][flac-metadata]

| field   | how it's resolved                                                  |
|:-------:|:------------------------------------------------------------------:|
| name    | handled by taglib ([title][title-taglib])                          |
| track number  | handled by taglib ([track][track-taglib])                    |
| album   | handled by taglib ([album][album-taglib])                          |
| album year | handled by taglib ([year][year-taglib])                         |
| album artist | handled by taglib (through PropertyMap's `ALBUMARTIST` key for everything except OGG where it is `PERFORMER` only the first value is used from the list, might be able to use [unified-album-artist-pr] with modification) |
| album artwork | handled by taglib                                            |
| artists  | handled by taglib (through PropertyMap's `ARTIST` because it exposes lists where possible) |
| duration | handled by taglib (through AudioProperties duration)              |

### Artwork
When adding a song to an album there can be multiple choices:
1. A square image file in the same directory as the file.
2. An image embedded in the tags.

The choice with the highest resolution is chosen. If a higher resolution asset
is found, the lower resolution image is replaced. If both assets have the same
resolution, the embedded image is chosen.

Artwork is collected from TagLib using the subclasses of TagLib::Tag
(TagLib::MP4::Tag::itemMap, TagLib::Ogg::XiphComment::pictureList and
TagLib::ID3v2::Tag::frameList). [Taglib2 has a unified interface for accessing
album artwork across tag formats which could be used also.][unified-artwork-pr]

### Usage of TagLib
After surveying the landscape of tools to parse an audio file's tags, the best
solution for our enviroment seems to be taglib. It is written in a rich,
flexible language and has bindings in many languages.

The rust binding of taglib, [taglib-rust] only supports taglib's simple API.
This design requires the full API for getting album artwork and the album artist
fields.

Artwork is considered from the same directory as the track if there is a square
image with a file name matching one of the names cover, cov, folder with the
extension jpeg, jpg, or png. The match is case insensitive.

Insertion
---------

At this point, we have normalized information about a track. Now it needs to be
added to the index. A song references an Artist and an Album (also an album
artist through the album). When importing a song, this information needs to be
added if it doesn't exist then linked to the song. This will happen in the
following order.

First the album artist. Equality is defined as having the same name.

1. If the artist doesn't exist, create a new artist with information from
  the tags.

2. If the artist does exist, continue to the next step.

Next, the album. Album equality is defined as having the same artist and name.

1. If album doesn't exist, create a new album with the information from the tags
  (album name, album artist id, album year, album artwork, album artist id).

2. If the album does exist but isn't linked to the album artist, link it.

At this point the album exists, is populated and is connected to an album
artist (which exists is and is populated).

Next, the track artists will be resolved following the same rules as the album
artist.

Now, all dependent information for a track has been added and the song can be
added.

Blob information (album artwork, audio files) will be stored as references in
the database and converted on the fly. If this is too slow, a cache can be added
in front or the files can be transcoded at sync time.

[artist-dupe]: https://distrokid.desk.com/customer/portal/articles/1329182-will-it-cause-problems-if-there-s-another-artist-with-the-same-name-as-me-

[unified-artwork-pr]: https://github.com/taglib/taglib/pull/655

[unified-album-artist-pr]: https://github.com/taglib/taglib/pull/716

[taglib-rust]: https://github.com/ebassi/taglib-rust

[taglib]: http://taglib.org/

[title-taglib]: http://taglib.org/api/classTagLib_1_1Tag.html#a481a505ee2c1cb9abe8f0cff82ff8b5e

[album-taglib]: http://taglib.org/api/classTagLib_1_1Tag.html#a0a00182da6392498b7aae580a3e3b185

[track-taglib]:
http://taglib.org/api/classTagLib_1_1Tag.html#a9c44e2c27ce019f7fab7db750becb07c

[artist-taglib]:
http://taglib.org/api/classTagLib_1_1Tag.html#ac1cbeed86f119214384196f4cb828374

[year-taglib]:
http://taglib.org/api/classTagLib_1_1Tag.html#a970c949d7544ed23f02ec54396d5882a

[vorbis-metadata]: https://www.xiph.org/vorbis/doc/v-comment.html#fieldnames

[flac-metadata]: https://xiph.org/flac/format.html#metadata_block_vorbis_comment

[mp4-metadata]: https://developer.apple.com/library/content/documentation/QuickTime/QTFF/Metadata/Metadata.html#//apple_ref/doc/uid/TP40000939-CH1-SW43

[schema]: https://github.com/forte-music/schema
[picard]: https://picard.musicbrainz.org/
[beets]: http://beets.io/
[lltag]: http://bgoglin.free.fr/lltag/
[mp3-metadata]: http://id3.org/id3v2.3.0#Declared_ID3v2_frames