##PostgreSQL

Näytä skeemat
```sql
SELECT SCHEMA_NAME FROM INFORMATION_SCHEMA.SCHEMATA
```

Listaa skeeman taulut
```sql
SELECT * FROM information_schema.tables WHERE table_schema = 'tekstitykki'
```

Näytä käyttäjän kaikki oikeudet 
```sql
select  * from information_schema.role_table_grants where grantee='YOUR_USER';
```

