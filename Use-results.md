Region data files can be downloaded individually from the interface RESULTS TABLE tab by using: 

* Source URI: clickable link to download the region data file corresponding to the selected item from the origin source (or to access the origin Web page, when a link is not available)
![one_line_source](images/one_line_source_new.png "one_line_source")
* Local URI: clickable link to download the region data file corresponding to the selected item from our system, when available 
![one_line_local](images/one_line_local_new.png "one_line_local")

Alternatively, in the RESULTS TABLE tab we provide:
- <img src="images/DOWNLOAD_TABLE_button.png" width="100"> button to download 
in .csv format the entire results table corresponding to the performed query.
- <img src="images/DOWNLOAD_LINKS_button.png" width="100"> button to download a files.txt file that contains the URLs to download the region data files 
corresponding to the performed query. The URLs correspond to endpoints of our local system. 
For specific sources (e.g., Cistrome) these are not available yet---for those files no link is provided.
A bash command such as: `xargs -L 1 curl -J -O -L < files.txt` can then be used
to download all the region data files on the user machine.
- <img src="images/GMQL_button.png" width="70"> button to generate a GMQL query that
can be used on the [GMQL system interface](http://gmql.eu).

For all three options, please be patient, if employed with big result sets: queries with many 
results can result in longer waiting download times.

