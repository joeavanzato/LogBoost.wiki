LogBoost is intended for the enrichment of logs - it contains the capability to parse certain types of structured logging to CSV as well as handling arbitrary text-based files that may or may not have an existing structure.

LogBoost always outputs to CSV format - the CSV will contain all detected 'keys' as columns if parsing a known-structured format as well as extra keys representing the per-line enrichment outputs for that specific record (row).

For all examples below, I assume that LogBoost.exe is located in the current working directory.  I will also assume that the user has acquired a free MaxMind API key and has placed that key inside a file named 

As a core example, lets take a CSV where a known column contains an IP address that we wish to gain additional context on within a directory such as "logs".  For this example, lets enrich with both the MaxMind data (Country, City, ASN) as well as DNS.  

`LogBoost.exe -logdir "logs" -dns`
This command will perform the following actions: