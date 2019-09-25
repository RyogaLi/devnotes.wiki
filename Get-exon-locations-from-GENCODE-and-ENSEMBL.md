Goal: get exon locations of all the genes (canonical transcript)

Download canonical transcript list from: http://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/

Download GENOCODE (here I used release 26) from: ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_26/gencode.v26.annotation.gtf.gz

1. How to read gtf/gff files in python (3.7)

```python
import gffutils
import pd

# create a db use gffutils
# read from gecode gtf file, create a db file
fn = gffutils.create_db(gencode, dbfn="gencode.db", disable_infer_genes=True, disable_infer_transcripts=True, force=True, keep_order=True, sort_attribute_values=True, merge_strategy="warning")
db = "gencode.db" # path to database

# load db file
db = gffutils.FeatureDB(db, keep_order=True)
# load canonical transcript id
df = pd.read_csv(canonical_file, sep="\t")
df.columns = ["chrom", "start", "stop", "ID", "ENST", "ENSG"]
can_list = df.ENST

output = {}
for gene in can_list:
  for i in db.childeren(gene, featuretype="exon", order_by="start"):
    chrom = i.chrom
    # build a dictionary to store the chr:start, stop information
    if output.get(chrom,-1) == -1:
      output[chrom] = [(i.start, i.end)]
    else:
      output[chrom].append((i.start, i.end))

```