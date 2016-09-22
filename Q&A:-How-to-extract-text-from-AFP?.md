
Use the parser to find StructuredFields of type **[PTX_PresentationTextData](https://github.com/afpdev/alpheusafpparser/blob/master/src/main/java/com/mgz/afp/ptoca/PTX_PresentationTextData.java)**.
This PTX_PresentationTextData contain objects of type **[PTOCAControlSequence](https://github.com/afpdev/alpheusafpparser/blob/master/src/main/java/com/mgz/afp/ptoca/controlSequence/PTOCAControlSequence.java)**.

Basically, PTOCAControlSequences are used to set all kind of parameters (like used font ID, positioning, orientation, etc.) for the following text.

Finally the actual text is contained in special PTOCAControlSequences of subtype **TRN_TransparentData** which has an attribute **transparentData** that contains the actual text in UTF8, already decoded from [EBCDIC](https://en.wikipedia.org/wiki/EBCDIC).

For reference review the AFP spec for [PTOCA (AFPC-0009-03)](http://afpcinc.org/wp-content/uploads/2016/04/PTOCA-Reference-03.pdf) , around Page 103.

