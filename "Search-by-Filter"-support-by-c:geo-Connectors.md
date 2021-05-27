\'Search by filter\' performs online cache searches e.g. on Geocaching.com or opencaching.de using a provided filter. 
However, search capabilities of these platforms are much more limited than what is available by c:geo filter system. Thus, depending on service capability, only part of the filter is executed online - the remainder is done in c:geo by further filtering the search result.

The following table lists the online search capabilities of the different caching platforms. All services only support AND filters (no OR filters and no filter inversion).
 
 
 | Attribute      | Geocaching.com                                | Okapi (e.g. opencaching.de)               |
 | -------------- | --------------------------------------------- | ------------------------------------------|                     
 | Name           | only whole words, pattern not supported       | yes, pattern supported                    |
 | Cache Type     | yes                                           | yes                                       |                     
 | Cache Size     | yes                                           | yes                                       |                     
 | Distance       | yes, boxed only                               | yes                                       |                     
 | Difficulty     | yes                                           | yes                                       |                     
 | Terrain        | yes                                           | yes                                       |                     
 | Favorites      | only minimum, only absolutes                  | only minimum                              |  
 | Status         | Own, Found, Disabled                          | Own, Found, Disabled, Archived            | 
 | Owner          | Exact User Id                                 | Exact user Id                             |
 | Found by       | Exact User Id, Only negation ("not found by") | Exact user Id, both positive and negation |
 | Placement date | yes                                           | no                                        |
 | Attributes     | yes, but blocked by API for cgeo              | no                                        |
 | Find Count     | no                                            | yes, min and max                          |