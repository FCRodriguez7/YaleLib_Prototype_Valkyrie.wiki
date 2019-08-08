# Solr Installation 
## 1). Setup Solr 
Solr = 7.7.1 ; https://archive.apache.org/dist/lucene/solr/7.7.1/
Download and Install Java JDK: `https://www.java.com/en/download/mac_download.jsp`
Solr core name= Valkyrie \
In the `solr-7.7.1/` directory:

1.  Start the server by using ```bin/solr start```
1.  Stop by using ```bin/solr stop```. 
1.  Create a core by using ```bin/solr create –c <solr_core_name>```. 
1.  The solr server must be on to create the solr core. 

## 2). Add solr url to the file: 
In `config/blacklight.yml` add the url of the solr core.
```Example url: http://127.0.0.1:8983/solr/<Solr_Core_Name> ```
 