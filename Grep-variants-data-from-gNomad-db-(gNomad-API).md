Start from gene name, grep variants from gNomad db and convert to dataframe.

1. Convert gene name to Ensembl ID

```python
def ensemble_id(gene_name):
  """
  Convert gene name to ensembl ID
  If no ensembl id associated with the gene
  Return False
  """
  server = "https://grch37.rest.ensembl.org" # use Grch37
  ext = "/xrefs/symbol/homo_sapiens/"+gene_name+"?"
  
  r = requests.get(server+ext, headers={ "Content-Type" : "application/json"}) 
  decoded = r.json() 
  if i["id"].startswith("ENSG"):
    return i["id"]
  return False
```

2. Use Ensembl ID to grep data from gNomad webpage

```python
def gnomad(gene_name):
  # convert gene name to ensembl ID 
  en_id = ensemble_id(gene_name)
  
  # create the query to submit to gnomad
  q = """ 
  {
  gene(gene_id: "%s") {
    variants(dataset: gnomad_r2_1) {
      consequence
      isCanon: consequence_in_canonical_transcript
      pos 
      variantId
      hgvs
      hgvsc
      hgvsp
      exome {
        af
      }
    }
  }
  """ % en_id
  
  # send request
  r = requests.post("https://gnomad.broadinstitute.org/api?", json={'query': q})
  if r.status_code != 200:
    time.sleep(300)
    r = requests.post("https://gnomad.broadinstitute.org/api?", json={'query': q})

  variants = r.json()
  variants_dict = variants["data"]["gene"]["variants"]
  # convert response to dataframe
  df = pd.DataFrame.from_dict(variants_dict)
  coding = df[df.hgvsp.notnull()]
  coding = coding[coding.isCanon]
```
```