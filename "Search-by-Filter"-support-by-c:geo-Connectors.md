\'Search by filter\' performs online cache searches e.g. on Geocaching.com or opencaching.de using a provided filter. 
However, search capabilities of these platforms are much more limited than what is available by c:geo filter system. Thus, depending on service capability, only part of the filter is executed online - the remainder is done in c:geo by further filtering the search result.

The following table lists the online search capabilities of the different caching platforms. All services only support AND filters (no OR filters and no filter inversion).
 
 
 | Attribute      | Geocaching.com                                                | Okapi (e.g. opencaching.de)               | SU (geocaching.su)      | 
 | -------------- | ------------------------------------------------------------- | ------------------------------------------|-------------------------|                     
 | Name           | only whole words, pattern not supported                       | yes, pattern supported                    | yes                     |
 | Cache Type     | yes                                                           | yes                                       | -                       |                    
 | Cache Size     | yes                                                           | yes                                       | -                       |                    
 | Distance       | yes, boxed only                                               | yes, boxed and circular                   | yes, boxed and circular |                    
 | Difficulty     | yes (one range)                                               | yes (one range)                           | -                       |                    
 | Terrain        | yes (one range)                                               | yes (one range)                           | -                       |                       
 | D/T Combined   | yes                                                           | -                                         | -                       |    
 | Favorites      | only minimum, only absolutes                                  | only minimum                              | -                       |    
 | Status         | Own, Found, Disabled                                          | Own, Found, Disabled, Archived            | -                       |   
 | Owner          | Exact User Id                                                 | Exact user Id                             | yes                     |   
 | Found by       | Exact User Id, foundBy + notFoundBy, multiple entries at once | Exact user Id, foundBy + notFoundBy       | -                       |   
 | Placement date | yes                                                           | no                                        | -                       |   
 | Attributes     | yes, but premium only                                         | no                                        | -                       |   
 | Find Count     | no                                                            | yes, min and max                          | -                       |   

Notes:
* **SU (geocaching.su)** only supports ONE search capability for a single request, it is not possible to combine multiple capabilities in one search request