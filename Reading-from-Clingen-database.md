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

conn.request("GET", "/alleles?skip=0&gene=%7Bgene%7D")

res = conn.getresponse()
data = res.read()

print(data.decode("utf-8"))
```