# YOYO Module

Lightweight Odoo module created as a minimal example. This README explains the files added, how to install the module into Odoo, and quick validation commands you can run locally.

## What this module contains

- `__manifest__.py` - module metadata and data file list
- `models/yoyo_model.py` - minimal model `yoyo.module` (fields: `name`, `description`, `active`)
- `models/__init__.py` - imports the model package
- `views/yoyo_model_views.xml` - tree & form views, an action and a simple menu
- `security/ir.model.access.csv` - basic access control entry

## Quick install (developer)

1. Place the `yoyo_module` folder in your Odoo addons path. The current location is:

   `C:\Users\softy\Documents\mark\YOYO-ODOO\yoyo_module`

2. Restart your Odoo server.

3. In Odoo UI: enable developer mode, go to Apps -> Update Apps List. Search for "YOYO" or "YOYO Module" and click Install.

If you run Odoo from source, ensure the parent folder (`C:\Users\softy\Documents\mark\YOYO-ODOO`) is included in your `addons_path`.

## Quick validation (syntax checks)

You can run a Python byte-compile to check for syntax errors in the new Python files. From a Bash shell (`bash.exe`) use:

```bash
python -m py_compile /c/Users/softy/Documents/mark/YOYO-ODOO/yoyo_module/models/yoyo_model.py \
  /c/Users/softy/Documents/mark/YOYO-ODOO/yoyo_module/models/__init__.py \
  /c/Users/softy/Documents/mark/YOYO-ODOO/yoyo_module/__manifest__.py
```

If `python` is not on your PATH, use the full path to your Python executable. Example (adjust to your install):

```bash
#/mnt/c/... example path - replace with your actual Python path
#/mnt/c/Users/softy/AppData/Local/Programs/Python/Python39/python.exe -m py_compile \
#  /c/Users/softy/Documents/mark/YOYO-ODOO/yoyo_module/models/yoyo_model.py
```

## Alternative: Scaffold a full module with Odoo

If you'd prefer a complete scaffold (with demo, tests, README template), run Odoo's scaffold command from the Odoo source root or environment:

```bash
./odoo-bin scaffold yoyo_module /c/Users/softy/Documents/mark/YOYO-ODOO
# or, if odoo is installed as a CLI entrypoint:
odoo scaffold yoyo_module /c/Users/softy/Documents/mark/YOYO-ODOO
```

Notes:
- The scaffold command fails if the target `yoyo_module` folder already exists. Scaffold to a temporary location if needed and copy files.

## Troubleshooting

- If the module doesn't show in Apps: make sure developer mode is enabled and the addons path includes the parent directory.
- If install fails with access/permission errors: check `security/ir.model.access.csv` for proper lines and model name (`model_yoyo_module`).
- If Python compile fails: open the mentioned file and inspect the syntax error message.

## Next steps you might want

- Add more fields and business logic to `models/yoyo_model.py`.
- Add unit tests under `tests/` and a demo data file under `data/`.
- Improve access rules to restrict write/create/unlink to specific groups.

If you want, I can also add a small test file or a richer README template—tell me which next step you'd like.
