# a success practice:

### 1. Using Pg rather than MySQL(notoriously slow...as stated in the doc)
  install Pg 8.3.6(again, as stated in the doc...). Newer OS does not have this version distribution. Normally they got newer versions.

  a. could build postgres8.3.6 from source
     fails due to gcc version --> install older version gcc(e.g.4.7), not a success
   
  b. find an machine with older OS?
     not practical

  c. using a **container** build from an image with older OS.

### 2.create db using biosqldb-pg.sql 
  psql -h * -p * -d * -a -f biosqldb-pg.sql
  connect to the pg server within the containter

### 3.execute load_ncbi_taxonomy.pl script
  nohup perl load_ncbi_taxonomy.pl --dbname * --driver "Pg" --host * --port * --verbose 2 --directory * 2>&1 &

