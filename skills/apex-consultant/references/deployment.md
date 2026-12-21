# Moving test -> live

"Move the app" almost always also means database objects. Data is never copied unless named explicitly; test data is older than live.

## Before
1. Backup live: schema (Data Pump) AND every application export. Confirm both succeeded and count rows.
2. Compare structures: tables, columns, code, views, triggers, sequences, indexes, grants. Note objects edited on live after test: keep or merge, do not overwrite.
3. Parse every source of the test app (regions, processes, LOVs, validations) against the live schema. ORA-00904/00942 = missing objects.
4. Compare app settings: ID, alias, schema, workspace, authentication, compatibility mode, debugging, static files, saved reports.
5. Tell the owner what will change, what will break, how to roll back. Get the yes.

## Database changes
- Additive first. Save the old source of anything replaced. `ddl_lock_timeout`.
- Never install an object that is invalid on test.
- A new trigger that compiles with errors blocks all DML on its table: check and disable at once. Read every new trigger for rules that could block live transactions or integrations.
- Count invalid objects before and after. A new column breaks positional inserts - look for them.

## Application import from SQL/Python
- `apex_util.set_workspace` first, else ORA-20987 "Security Group ID is invalid".
- `apex_application_install`: set workspace, application id, schema, alias, name, `generate_offset`, then `install(p_source => ..., p_overwrite_existing => true)`.
- Export via SQL: `apex_export.get_application` - boolean parameters cannot be passed from plain SQL.
- A large export over a home upload line can take many minutes; check the session is receiving data before assuming it hangs, and never start a second import meanwhile.
- After import re-check debugging and compatibility mode; they can differ from what live had.

## After
- Login page, home, the most used pages (from the activity log), one dialog opened the normal way.
- `apex_workspace_activity_log.error_message`, scheduler job failures, invalid objects, new business rows still arriving.
- Ask a real user to do one save of each money document.
- Write down what moved, what did not, and the exact rollback command.
