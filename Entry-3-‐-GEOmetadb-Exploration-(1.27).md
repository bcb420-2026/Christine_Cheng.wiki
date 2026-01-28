Numerous fails while trying to download the .sqlite file:
`Warning in .rs.downloadFile(url = url_geo, destfile = localfile, mode = "wb") :`
  `downloaded length 286487856 != reported length 1099578351`
`Warning in .rs.downloadFile(url = url_geo, destfile = localfile, mode = "wb") :`
  `URL 'https://gbnci.cancer.gov/geo/GEOmetadb.sqlite.gz': Timeout of 60 seconds was reached`
`Error in .rs.downloadFile(url = url_geo, destfile = localfile, mode = "wb") : `
  `download from 'https://gbnci.cancer.gov/geo/GEOmetadb.sqlite.gz' failed`

Solution:
- removing previous partially downloaded (no corrupt) files:
`> unlink("GEOmetadb.sqlite.gz")`
`> unlink("GEOmetadb.sqlite")`
- prolonging download timeout option to ensure download is completed:
`> options(timeout = 600)  # 10 minutes`