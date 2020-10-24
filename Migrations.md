# Halloween Update (24th October)

To migrate your local databases:

```sql
ALTER TABLE profile ALTER COLUMN course TYPE varchar(100);
UPDATE profile SET course='Computer Science (Human Computer Interaction)' WHERE course='Human Computer Interaction';
```
