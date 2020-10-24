# Halloween Update (24th October)

Update profiles to have courses as a varchar rather than an enum.

```sql
ALTER TABLE profile ALTER COLUMN course TYPE varchar(100);
UPDATE profile SET course='Computer Science (Human Computer Interaction)' WHERE course='Human Computer Interaction';
DROP TYPE profile_course_enum;
```
