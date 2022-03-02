### To migrate DB
from `/server`
```
flask db migrate
flask db upgrade
```


In a worst case scenario run `flask db stamp head` before running `migrate`