### Testing the server
```bash
cd server/
DATABASE_URL=sqlite:///test.db flask db upgrade
DATABASE_URL=sqlite:///test.db pytest tests.py
```