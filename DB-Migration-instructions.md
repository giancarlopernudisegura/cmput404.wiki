### To migrate DB
from `/server`
```
flask db stamp head
flask db migrate
flask db upgrade
```
