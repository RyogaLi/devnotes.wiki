Clingen Database

> ClinGen is a National Institutes of Health (NIH)-funded resource dedicated to building a central resource that defines the clinical relevance of genes and variants for use in precision medicine and research.

Links 
* [Clingen home page](https://clinicalgenome.org/)
* [Clingen API ](https://allele-registry.tech-docs.io/)

Using python(3)

* Basic command to get variants from Cligen using gene symbol

```python
import http.client

conn = http.client.HTTPSConnection("reg.genome.network")

conn.request("GET", "/alleles?skip=0&gene=LDLR")

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

* Multiple alleles 

```python
import http.client

conn = http.client.HTTPSConnection("reg.genome.network")

conn.request("GET", "/alleles?limit=100&skip=0&gnomAD.id=5-112043382-A-G&ExAC.id=5-112043382-A-G&MyVariantInfo_hg38.id=chr9%3Ag.104858554G%3EA&MyVariantInfo_hg19.id=chr9%3Ag.107620835G%3EA&ClinVar.RCV=RCV000196794&ClinVar.variationId=214835&dbSNP.rs=369602258")

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```

* Get 
