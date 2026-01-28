## Issues downloading the SQLite database:
Numerous fails while trying to download the .sqlite file:

`Warning in .rs.downloadFile(url = url_geo, destfile = localfile, mode = "wb") :`
  `downloaded length 286487856 != reported length 1099578351`

`Warning in .rs.downloadFile(url = url_geo, destfile = localfile, mode = "wb") :`
  `URL 'https://gbnci.cancer.gov/geo/GEOmetadb.sqlite.gz': Timeout of 60 seconds was reached`

`Error in .rs.downloadFile(url = url_geo, destfile = localfile, mode = "wb") : `
  `download from 'https://gbnci.cancer.gov/geo/GEOmetadb.sqlite.gz' failed`

**Solution**:
- removing previous partially downloaded (no corrupt) files:
`unlink("GEOmetadb.sqlite.gz")`
`unlink("GEOmetadb.sqlite")`
- prolonging download timeout option to ensure download is completed:
`options(timeout = 600)  # 10 minutes`

***
## Bookdown (section 6) Exercises:
_NOTE: As of submission (January 27, 2026), I'm experiencing issues with Docker and getting the container to start up, which prevented me from saving the appropriate changes and rendering the bookdown properly. All exercise answers are instead synthesized below from my local copy. The bookdown will be properly updated, rendered, and pushed to the remote repo ASAP._

Code to generate database metadata for the 4 GEO Series in question:
`gse_ids <- c(`
  `"GSE201427",`
  `"GSE166530",`
  `"GSE162183",`
  `"GSE186458"`
`)`

`series_query <- paste0(`
  `"SELECT gse, title, summary, overall_design, type, pubmed_id`
   `FROM gse `
   `WHERE gse IN ('",`
  `paste(gse_ids, collapse = "','"),`
  `"')"`
`)`

`gse_info <- dbGetQuery(con, series_query)`
`gse_info`

### Answers
1.  **What type of data is it? Describe it.** (platform technology; e.g., high-throughput sequencing, array)

Based on the entries under the 'type' column, all 4 GSE results from high-throughput sequencing.

2.  **What disease or model is it using?** (infer from series title/summary/platform organism)

Inferencing from details in the 'overall_design' and 'summary' columns, all 4 datasets are sourced from human samples. GSE162183 modelled human psoriasis, GSE166530 modelled SARS-CoV-2, GSE186458 looked at human DNA methylation markers overall, and GSE201427 modelled cancer. 

3.  **How many samples are there? What type of data is associated with the record?**

Using (`table(gsm_info$gse)`), there are 6, 41, 253, and 8 samples, respectively. GSE162183 had single-celled RNA-seq data, GSE166530 appeared to have bulk RNA-seq data, GSE186458 had DNA methylation data, and GSE201427 also had RNA-seq data.

4.  **How many control and how many disease?**

I tried to use the following code:

`control_pattern <- "(control|normal|healthy|wild[- ]?type)"`
`disease_pattern <- "(tumou?r|cancer|patient|disease|mutant|treated)"`

`gsm_info$combined_text <- paste(`
  `gsm_info$title,`
  `gsm_info$source_name_ch1,`
  `gsm_info$characteristics_ch1,`
  `sep = " "`
`)`

`gsm_info$group <- NA`
`gsm_info$group[grepl(control_pattern, gsm_info$combined_text, ignore.case = TRUE)] <- "Control"`
`gsm_info$group[grepl(disease_pattern, gsm_info$combined_text, ignore.case = TRUE)] <- "Disease"`

`table(gsm_info$gse, gsm_info$group, useNA = "ifany")`

However, the resulting table had too many condition states that did not fit into the defined control/disease patterns. Instead I used code like: 

`subset(`
  `gsm_info,`
  `gse == "GSE201427",`
  `c("gsm", "title", "characteristics_ch1")`
`)`

After manual inspection, the data sets have the following control:disease ratios:
- GSE201427 - 5:3
- GSE166530 - 5:36
- GSE162183 - 3:3
- GSE186458 - 254:0

5.  \*\*Can you find out any information about the GEO dataset - GSE264108. Why or Why not?

Running the following query resulted in 0 rows of results:

`dbGetQuery(`
  `con,`
  `"SELECT * FROM gse WHERE gse = 'GSE264108'"`
`)`

No information could be found about GSE264108 using this package. However a search on the GEO website yielded the following record: <https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE264108>. It indicates that the data set was submitted in 2024 and made public only in 2025. As mentioned during lecture, the cached version of GEO that is the basis of the `GEOmetadb` package hasn't been updated in several years, meaning that GSE264108 likely couldn't be found since it was published more recently and `GEOmetadb` hasn't been updated yet.