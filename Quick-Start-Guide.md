LogBoost is intended for the enrichment of logs - it contains the capability to parse certain types of structured logging to CSV as well as handling arbitrary text-based files that may or may not have an existing structure.

LogBoost always outputs to CSV format - the CSV will contain all detected 'keys' as columns if parsing a known-structured format as well as extra keys representing the per-line enrichment outputs for that specific record (row).

For all examples below, I assume that LogBoost.exe is located in the current working directory.  I will also assume that the user has acquired a free MaxMind API key and has placed that key inside a file named mm_api.txt.

As a core example, lets take a CSV where a known column contains an IP address ("IPAddress" for the example) that we wish to gain additional context on within a directory such as "logs".  For this example, lets enrich with both the MaxMind data (Country, City, ASN) as well as DNS.  

`LogBoost.exe -logdir "logs" -ipcol "IPAddress" -dns`

This command will perform the following actions:
* Look for any .csv files within the directory "logs"
* Look for MaxMind API key in environment variable first, then inside mm_api.txt within the current working directory
* Download MaxMind Database to CWD if they do not exist using the discovered API key
* Iterate through all discovered CSVs looking for column "IPAddress"
    * For each record, the IPAddress column is inspected - if it is determined to be a valid IP address, that value is enriched using both the downloaded MaxMind Databases as well as a live DNS reverse lookup.
* The enriched output will be stored using the original filename but inside a directory named "output".

If we are unsure of which column an IP address will be stored in or if the column isn't a 'clean' IP address value, we can use regex to identify the first non-private IP address in each record like below;

`LogBoost.exe -logdir "logs" -regex -dns`