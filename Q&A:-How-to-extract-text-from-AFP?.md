
Use the parser to find StructuredFields of type **PTX_PresentationTextData**.
This PTX_PresentationTextData contain objects of type **PTOCAControlSequences**.

Basically, PTOCAControlSequences are used to set all kind of parameters (like used font ID, positioning, orientation, etc.) for the following text.

The actual text is contained in special PTOCAControlSequences of subtype **TRN_TransparentData** which has an attribute **transparentData** that contains the actual text in UTF8, already decoded from EBCDIC.

For reference review the AFP spec for PTOCA, around Page 103.
