## Steps to Debug Quetzal Project

* First clone the Quetzal project from [**here**](https://git.cm-elsevier.com/elssie/poc-elssie-knowledge-management).
* Open Project in Intellij IDEA and go to Run/Debug Configurations **Run** -> **Edit Configurations** -> **+**(Add New Configuration[Alt + Insert]) -> **Remote**.
* Now, write the Name for your remote configuration and from Configuration tab write port as **7777** and then, click Ok.
* Update load-setup.sh script **JAVA_OPTS** variable as :- 

> `JAVA_OPTS="$_JAVA_OPTIONS -Dfile.encoding=UTF-8 -Xdebug -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=7777"`

### Debug Project for Triples Ingestion
* Create a /data/tmp folder onto your machine at the root level and Put the test.nt (or *.nt file) into the /data folder (You can find .nt file on [**Confluence Page**](https://confluence.elsevier.com/display/ELSSIE/Running+SPARQL+Queries+on+Quetzal))
* Export DATAFILE and FILETYPE in **dockerEnvt.sh** script under **docker** package. 

> `export DATAFILE=<path_to_nt_file>`

> `export FILETYPE=nt`

* Add checkpoints and Run script **dockerLess-runLoadPostgres.sh** under postgresql package to start debugging through remote configuration.

### Debug Project to Infer Schema

* Go to directory **quetzal/com.ibm.research.quetzal.core/docker/postgresql**.

* Write a sparql query in a file and put it in it any directory or **quetzal/com.ibm.research.quetzal.core/docker/queries**. 

**sample-query.sparql**
> `PREFIX elsi: <http://data.elsevier.com/elsi.owl#>`
> `SELECT ?val`
> `WHERE`
> `{`
> `elsi:molecule_m10_CHEBI_33250_10_a3 elsi:has_valence ?val .`
> `}`
> `limit 10`

* Edit file **quetzal/com.ibm.research.quetzal.core/docker/dockerEnvt.sh** and **set export GG=true/false** (set to true if wants to run query on gridgain)

* Update **scripts/run-dir.sh** script **_java_** as :- 
> `java -Xdebug -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=7777 -Xmx2048M junit.textui.TestRunner com.ibm.rdf.store.sparql11.DirectoryDriver`

* Now, Add checkpoints and Run script : **sudo bash run-dir.sh ${QUERY_DIR}** under postgresql package to start debugging through remote configuration.

