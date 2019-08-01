A summary of downloading and decrypting dataset from dbGap. 
(Full version: https://www.ncbi.nlm.nih.gov/books/NBK36439/)

	1. Download and install Aspera (path on bc: `/home/rothlab1/rli/.aspera/connect/`)
	2. Select and save data files information in a “cart” file (path on bc: )
	3. Configure SRA toolkit. (Download here: https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software)
		a. Login to PI’s dbGaP account.
		b. Under the “My Projects” tab, find the project where download data belong. Click on the link named “get dbGaP repository key” in the “Actions” column. Save the key (.ngc) file.
	4. A dbGaP project directory should be created as soon as the dbGaP repository key is imported. The default location of the dbGaP project directory is similar to the following.
		1. `/home/foo/ncbi/dbGaP-2000` (on a Linux terminal) or `/Users/foo/ncbi/dbGaP-2000` (on a Mac terminal) or `C:\Users\foo\ncbi\dbGaP-2000` (on a Windows DOS terminal)
	5. Under the dbGaP project directory, for large data download: (path to prefetch: `/home/rothlab1/rli/ncbi/sratoolkit.2.9.2-centos_linux64/bin/`)
	`prefetch -X 200G -t ascp -a “%ASPERA_CONNECT_DIR%/bin/ascp|%ASPERA_CONNECT_DIR%/etc/asperaweb_id_dsa.openssh” cart-file-name (or SRR accession)`
	6. To decrypt data: 
	`/home/rothlab1/rli/ncbi/sratoolkit.2.9.2-centos_linux64/bin/vdb-decrypt *.ncbi_enc output_path`
	7. To list files in a cart file
`/home/rothlab1/rli/ncbi/sratoolkit.2.9.2-centos_linux64/bin/prefetch --list /cart_file`