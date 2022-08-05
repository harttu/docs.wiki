##PostgreSQL

Listaa skeeman taulut
```sql
SELECT * FROM information_schema.tables WHERE table_schema = 'tekstitykki'
```

Näytä käyttäjän kaikki oikeudet 
```sql
select  * from information_schema.role_table_grants where grantee='YOUR_USER';
```