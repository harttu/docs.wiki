##PostgreSQL

Näytä käyttäjän kaikki oikeudet 
```sql
select 
 * 
from information_schema.role_table_grants 
where grantee='YOUR_USER'
;

```