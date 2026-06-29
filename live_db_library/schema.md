imparare a modellizzare una struttura dati di realtà.

In questo esempio strutturiamo il database che modellizza una biblioteca 

## Tables

- books
- loans
- users
- copies 
- genres
- conditions



### Table: books 

- id: 
- title: 
- author: 
- plot: 
- age_range
- note

### Table: - genres

- id
- name
- slug

### Pivot table: book_genre
- id
- book_id
- genre_id

### Table: copies

- id 
- book_id (FK)
- condition_id (FK) 
- isbn: 
- cover_image: 
- publisher: 
- year: 
- is_available?:
- language: 
- note: 
- posizion: 

### Table: loans

- id 
- copy_id (FK)
- user_id (FK)
- start_date
- end_date


### Table: - conditions

- id
- name
- slug





### Table: users 

- id
- name
- last_name
- address
- email
- phone
- registration_number

