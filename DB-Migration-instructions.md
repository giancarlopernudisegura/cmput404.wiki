### Initalize
in `/server` run:
```bash
touch app.db
flask db migrate
flask db upgrade
```

### To migrate DB
from `/server`
```
flask db migrate
flask db upgrade
```


If the migration is broken because of an empty db and you absolutely need the tables filled, in a worst case scenario run `flask db stamp head` before running `migrate`. 