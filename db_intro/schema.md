In questo esempio, modelliziamo una tabella per memorizzare le informazioni riguardanti i libri di una biblioteca(non un negozio)

## Table name: (books)
- id: INT || BIGINT AI NOT NULL UNIQUE PK
- isbn: CHAR(13) UNIQUE NOT NULL INDEX --> L'ISBN HA SEMPRE 13 CIFRE. UTILIZZO char COME UNA STRINGA
- author: VARCHAR(180) NOT NULL 
- title: VARCHAR(255) NOT NULL --> USO IL MASSIMO DEI CARATTERI PER SICUREZZA
- publisher: VARCHAR(50) NOT NULL 
- posizione: VARCHAR (20) NOT NULL UNIQUE
- is_available?: TINYINT  NOT NULL
- year: YEAR NULL
- plot: TEXT NUL
- language: CHAR(5) DEFAULT(it-IT) --> ES. it-IT
- serie: VARCHAR (20) NULL
- note: TEXT NULL 

<!--
- Libri o Books
- biblioteca
- book list 
- book table 
- library database
- archivio 

--!>


