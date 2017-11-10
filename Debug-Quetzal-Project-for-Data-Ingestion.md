### Steps to Debug Quetzal Project

* First clone the Quetzal project from [here](https://git.cm-elsevier.com/elssie/poc-elssie-knowledge-management).
* Open Project in Intellij IDEA and go to Run/Debug Configurations **Run** -> **Edit Configurations** -> **+**(Add New Configuration[Alt + Insert]) -> **Remote**.
* Now, write the Name for your remote configuration and from Configuration tab write port as **7777** and then, click Ok.
* Create a /data/tmp folder onto your machine at the root level and Put the test.nt (or *.nt file) into the /data folder (You can find .nt file on [Confluence Page](https://confluence.elsevier.com/display/ELSSIE/Running+SPARQL+Queries+on+Quetzal))
* Export DATAFILE and FILETYPE in **dockerEnvt.sh** script under **docker** package. 

> `export DATAFILE=<path_to_nt_file>`

> `export FILETYPE=nt`

* After exporting, update load-setup.sh script **JAVA_OPTS** variable as :- 

> `JAVA_OPTS="$_JAVA_OPTIONS -Dfile.encoding=UTF-8 -Xdebug -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=7777"`

* Add checkpoints and Run script **dockerLess-runLoadPostgres.sh** under postgresql package to start debugging through remote configuration.
