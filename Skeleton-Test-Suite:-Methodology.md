##Introducing the skeleton test suite and future signature development methodology

The skeleton test suite provides a mechanism of creating file format 'shells', or, skeleton files that test the matching algorithm of the DROID format identification tool and test the integrity and discreteness of DROID compatible format signatures, that is, ensuring a one-to-one (1:1) relationship between a signature and the 'file-format' it matches. 

Copy and paste the sequence ```CA FE BA BE``` into a hex editor, save it, preferably with a meaningful name and a .class extension and the file created will identify in DROID as Java Compiled Object Code, x-fmt/415, (DROID signature file V63).

[[class-shell.png|alt=alt text]]

**_Figure 1: Hex representation of the new class-shell.class file_**

[[class-id.png|alt=alt text]]

**_Figure 2: DROID Identification for class-shell.class_**

Because this byte sequence is so short and the signature so specific, it is unlikely that it would clash with another in the PRONOM database. A signature for a format that, for example, is only looking for the hex sequence ```CAFE``` at the beginning of a file, or one including DROID regular expression syntaxt, e.g. ```CA[FA:FF]{1}BE``` will match this file. By creating the skeleton file and checking its identification in DROID we can **prove** that no signatures with a similar footprint exist in PRONOM; further testing of new signatures against this file and files representing the rest of the signatures in the PRONOM database in future can **prove** that no signatures are put into the database which will jeopardise the uniqueness of this identification. This is the premis on which this work is based. 

###Benefits

While still attempting to understand the benefits of this approach, some are immediately apparent:


###Shortfalls

Equally, there are shortfalls which cannot be addressed by this approach, or at least, be _easily_ addressed by this approach: