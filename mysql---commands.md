### wyświetlenie wszystkich baz:
`show databases; `

### przejście do konkretnej bazy danych:
`use <db_name>;`

### wyświetlenie tabel:
`show tables;`

### wyświetlenie informacji o tabeli:
`describe <nazwa_tabeli>;`


# ### instalacja bazy na kompie

### 1. Na serwerze: 
`sudo mysqldump project_1 > dump.sql`

### 2. Na swoim komputerze (na linuxie):
`scp asia@54.93.46.73:dump.sql ./`

**Jeśli nie masz zainstalowanego mysql-server:**
`sudo apt-get install mysql-server -y`

Następnie:
`sudo mysql -u root -p project1 < dump.sql`






