Goal: get exon locations of all the genes (canonical transcript)

Download canonical transcript list from: http://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/

Download GENOCODE (here I used release 26) from: ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_26/gencode.v26.annotation.gtf.gz

1. How to read gtf/gff files in python (3.7)

```python
import gffutils

# create a db 
fn = gffutils.create_db(gencode, dbfn="gencode.db", disable_infer_genes=True, disable_infer_transcripts=True, force=True, keep_order=True, sort_attribute_values=True, merge_strategy="warning")
db = "gencode.db" # path to database

# load db 
db = gffutils.FeatureDB(db, keep_order=True)
# load canonical
can_list = 

# build a dictionary to store the chr:start, stop information
# grep all the mutations within those regions
```