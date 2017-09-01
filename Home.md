# Assignment 1

## Installation and Configuration steps
* Install Flask:
  
  `pip install Flask`
* Download glassfish 
  http://download.oracle.com/glassfish/5.0/promoted/latest-glassfish.zip
  * unzip it to a folder after downloading
  * Go to bin/asadmin and execute the following command
   `asadmin create-domain --adminport 6000 --profile developer --user admin --instanceport 10080 domain2 `
  * After successful domain creation, start the domain
    `asadmin start-domain domain2` 
*   
  