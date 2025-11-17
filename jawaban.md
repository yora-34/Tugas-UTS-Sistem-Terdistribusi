1. Teroma CAP dan Base :
CAP  : Berfokus Pada Trade Off Teoretis 
sedangkan BASE : Filosofi Praktis untuk Sistem yang memilih Avaibility dan partition Tolerance
Contoh nya : jika aku upload file langsung lewat UI Github , maka Github Menerima Commit dari banyak Klien

2. GraphQL dan Komunikasi antar proses pada sistem Terdistribusi
menurut aku, GraphQL itu Bahasa Kueri untuk Api
dan kalau dalam sistem Terdistribusi, GraphQL itu bertindak Sebagai Koordinator atau Penyimpul
peran nya adalah : - Menerima permintaan komplek dari klien
                   - Mengurangi Chit Chat

   untuk Diagram nya aku memakai Mermaid , ini dia diagram nya:

   flowchart LR
   A(Client App)
   subgraph Services
   s1[user service]
   s2[order service]
   s3[inventory service]
   s4[pricing service]
   end
   G → (RPC/HTTP/gRPC) s1
   G → (RPC/HTTP/gRPC) s2
   G → (RPC/HTTP/gRPC) s3
   G → (RPC/HTTP/gRPC) s4


   3. Buat Streaming Replication di PostgreSQL
      Karena Saya Tidak Laptop dan Mengerjakan Soalnya Di Hape Jadi saya Kerjain Disini saja
      

      struktur Proyek :
      pg-streaming-replication
      docker-compose.yml
      primary/
      Dockerfile
      init-primary.sh
      replica/
      Dockerfile
      start-replica.sh
      README.md

      ------

      Docker-Compose :
      version: 1 .5
      services:
      primary:
      build: ./primary
      container_name: pg-primary
      environment:
      - POSTGRES_PASSWORD=primary777
      - POSTGRES_USER=postgres
      - PG_REPL_USER=repl
      - PG_REPL_PASSWORD=replpass
      volumes:
      - primary-data:/var/lib/postgresql/data
      ports:
      - "7762:7762"
      networks:
      - pg-net
     
        replica:
        build: ./replica
        container_name: pg-replica
        environment:
        - POSTGRES_PASSWORD=replica777
        - POSTGRES_USER=postgres
        - PG_PRIMARY_HOST=primary
        - PG_PRIMARY_PORT=5432
        - PG_REPL_USER=repl
        - PG_REPL_PASSWORD=replpass
        depends_on:
        - primary
        volumes:
        - replica-data:/var/lib/postgresql/data
        ports:
        - "7763:7762"
        networks:
        - pg-net
       
        volumes:
        primary-data:
       replica-data:

       networks:
       pg-net:
      
      penjelasan singkat : 
      Dua service: primary (port 7762) dan replica (dibuka di host pada port 7763).
   
      ----------

      Primary.docker :

      FROM postgres:15
      COPY init-primary.sh /docker-entrypoint-initdb.d/init-primary.sh
      RUN chmod + /docker-entrypoint-initdb.d/init-primary.sh

    ----------

   Primary.sh :
    set -e
    cat >> "$PGDATA/postgresql.conf" <<'EOF'
    wal_level = replica
    max_wal_senders = 5
    max_replication_slots = 5
    wal_keep_size = 48MB
    listen_addresses = '*'
    EOF

   cat >> "$PGDATA/pg_hba.conf" <<'EOF'
   host    replication    repl    0.0.0.0/0    md5
   host    all            all     0.0.0.0/0    md5
   EOF
   
   psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" <<-EOSQL
   CREATE ROLE repl WITH REPLICATION LOGIN ENCRYPTED PASSWORD 'replpass';
   EOSQL

   Penjelasan Singkat : Script ini berjalan sekali saat "initdb"

   ----------


   replica.docker

   FROM postgres:15
   COPY start-replica.sh /usr/local/bin/start-replica.sh
   RUN chmod + /usr/local/bin/start-replica.sh
   ENTRYPOINT ["/usr/local/bin/start-replica.sh"]

   --------
   replica.sh :
   set -e
   PGDATA=/var/lib/postgresql/data
   PRIMARY_HOST=${PG_PRIMARY_HOST:-primary}
   PRIMARY_PORT=${PG_PRIMARY_PORT:-7762}
   REPL_USER=${PG_REPL_USER:-repl}
   REPL_PASSWORD=${PG_REPL_PASSWORD:-replpass}

   if [ -z "$(ls -A ${PGDATA} 2> dev/null)" ];
   then echo "Tidak Menemukan Data di ${PGDATA} — melakukan pencadangan basis dari primer..."..."
   
   until pg_isready -h "${PRIMARY_HOST}" -p "${PRIMARY_PORT}" -U postgres >/dev/null 2>&1; do
   echo "Menunggu untuk primary (${PRIMARY_HOST}:${PRIMARY_PORT})..."
   sleep 1
   done
      

  echo "${PRIMARY_HOST}:${PRIMARY_PORT}:*:${REPL_USER}:${REPL_PASSWORD}" > /tmp/.pgpass
  chmod 600 /tmp/.pgpass
  export PGPASSFILE=/tmp/.pgpass


  pg_basebackup -h "${PRIMARY_HOST}" -p "${PRIMARY_PORT}" -D "${PGDATA}" -U "${REPL_USER}" -Fp -Xs -P -R
 
  echo "Base backup finished."
  else
  echo "Data directory not empty, starting as normal Postgres instance."
  fi
  
  exec docker-entrypoint.sh postgres

  Penjelasan Singkat : Saat container replika start, script memeriksa apakah PGDATA kosong.


  langkah-langkah 
  -menjalankan sistem 
  -mengecek bahaa replication berkerja 
  -uji insert data
                    
