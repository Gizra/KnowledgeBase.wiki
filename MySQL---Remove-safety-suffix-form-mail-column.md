To remove a suffix (".test") that was added to migrated user emails, use this UPDATE:
```SQL
UPDATE users 
SET mail = TRIM(TRAILING '.test' FROM mail) 
WHERE SUBSTRING(mail, -5) = '.test';
```