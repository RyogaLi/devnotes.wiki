**What is MD:Z tag in SAM file?**

> MD:Z: A string representation of the mismatched reference bases in the alignment. See SAM Tags format specification for details. Only present if SAM record is for an aligned read.

**How to read MD:Z tag in SAM file?**

1. MD:Z string only considers aligned regions, if the read is soft clipped, MD:Z tag starts at the aligned base.

_Example_
```
NB501055:59:HCF5YBGXB:1:21312:10386:18903	16	MTHFR	1475	44	1S149M	*	ATTTGAAGTCTTCGTTCTCCACCTCTCGGGAGAACCAAACCGGAATGGTCACAAAGTGACTTGCCTGCCCTGGAACGATGAGCCCCTGGCGGCTGAGACCAGCCTGCTGAAGGAGGAGCTGCTGCGGGTGAACCGCCAGGGCATCCTCAC	/EAA<<<AA/AA/E/E<AAEA/EE<E<AEAAAAEEEEEEEEEA/A//EEEEEEEEEEEEEEAEEE/EAEEEAAEEEE/EEE/EEEAEEEEEEEEEEEEEEEEEEEEEEEEEEEEEAEEEE<EEEEEEEEEEEEEEEEEEEEEEEEAAAAA	AS:i:279	XN:i:0	XM:i:3	XO:i:0	XG:i:0	NM:i:3	MD:Z:11T5T0T130	YT:Z:UU

Sequence:ATTTGAAGTCTTCGTTCTCCACCTCTCGGGAGAACCAAACCGGAATGGTCACAAAGTGACTTGCCTGCCCTGGAACGATGAGCCCCTGGCGGCTGAGACCAGCCTGCTGAAGGAGGAGCTGCTGCGGGTGAACCGCCAGGGCATCCTCAC
CIGAR: 1S149M
MD:Z: 11T5T0T130

Alignment: (Blast) Alignement starts at the second position. 
After the first 11 bp, reference is T and alt is C, then after 5bp, 
T>C T>C and 130bp mapped perfectly

Query  1294  TTTGAAGTCTTTGTTCTTTACCTCTCGGGAGAACCAAACCGGAATGGTCACAAAGTGACT  1353
             ||||||||||| |||||  |||||||||||||||||||||||||||||||||||||||||
Sbjct  2     TTTGAAGTCTTCGTTCTCCACCTCTCGGGAGAACCAAACCGGAATGGTCACAAAGTGACT  61

Query  1354  TGCCTGCCCTGGAACGATGAGCCCCTGGCGGCTGAGACCAGCCTGCTGAAGGAGGAGCTG  1413
             ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
Sbjct  62    TGCCTGCCCTGGAACGATGAGCCCCTGGCGGCTGAGACCAGCCTGCTGAAGGAGGAGCTG  121

Query  1414  CTGCGGGTGAACCGCCAGGGCATCCTCAC  1442
             |||||||||||||||||||||||||||||
Sbjct  122   CTGCGGGTGAACCGCCAGGGCATCCTCAC  150

```

_Code_
```
# check starting point of the sequence, remove soft clipped bases and adjust for location
if cigar[0][1] =="S":
    start_pos -= cigar[0][0]
```

2. Split MD:Z string using regular expression mapping
```
# split the string into chunks with mutations 
# input: 13C14T0T0G14
# i.e ['13C', '14T', '0T', '0G']
import re
mdz = "13C14T0T0G14"
mdz = re.findall('.*?[.ATCG]', mdz) 
r = re.compile("([0-9]+)([a-zA-Z\^]+)")
# for each item in the list, separate the number and letter
for i in mdz:
  m = r.match(i)
  match_len = m.group(1) # int
  base = m.group(2)
```

3. Deletion represented by MD:Z tag


4. Mixed deletion and insertion
  In the case where there are both deletion and insertion in the read, we can identify the insertion by locating "I" in the 
CIGAR string. 

_Example_
```
NB501055:59:HCF5YBGXB:4:22410:6661:12353	0	MTHFR	1473	44	26M1D2M1I121M TCTTTGAAGTCTTCGTTCTTTACCTCCGTGGAGAACCAAACCGGAATGGTCACAAAGTGACTTGCCTGCCCTGGAACGATGAGCCCCTGGCGGCTGAGACCAGCCTGCTGAAGGAGGAGCTGCTGCGGGTGAACCGCCAGGGCATCCTCA	AAAAAEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEAEEEE<AAAEEEEEAEAAEAA	AS:i:275	XN:i:0	XM:i:1	XO:i:2	XG:i:2	NM:i:3	MD:Z:13T12^T123	YT:Z:UU

CIGAR: 26M1D2M1I121M
MD:Z: 13T12^T123

Alignment: 
Query  1292  TCTTTGAAGTCTTTGTTCTTTACCTCTCG-GGAGAACCAAACCGGAATGGTCACAAAGTG  1350
             ||||||||||||| |||||||||||| || ||||||||||||||||||||||||||||||
Sbjct  1     TCTTTGAAGTCTTCGTTCTTTACCTC-CGTGGAGAACCAAACCGGAATGGTCACAAAGTG  59

Query  1351  ACTTGCCTGCCCTGGAACGATGAGCCCCTGGCGGCTGAGACCAGCCTGCTGAAGGAGGAG  1410
             ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
Sbjct  60    ACTTGCCTGCCCTGGAACGATGAGCCCCTGGCGGCTGAGACCAGCCTGCTGAAGGAGGAG  119

Query  1411  CTGCTGCGGGTGAACCGCCAGGGCATCCTCA  1441
             |||||||||||||||||||||||||||||||
Sbjct  120   CTGCTGCGGGTGAACCGCCAGGGCATCCTCA  150
```

_Code_
