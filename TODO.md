# TODO (login admin fix)

- [ ] Fix app startup to ensure seeding of default users (admin/responsible) with correct password hashes runs against the same DB used by the login form.
- [ ] Align run.py / create_app() entrypoint to use the correct create_app implementation (api_fixed.py vs api_new.py) if needed.
- [ ] Verify admin credentials expected by login.html (admin / admin123) match seeded values.
- [ ] Remove/avoid conflicts with old DB seed logic (init_db.sql vs SQLAlchemy-generated).
- [ ] Run quick manual test: start app, login as admin, confirm redirected and no flash error.

