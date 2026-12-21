# Security review checklist

- [ ] Every page requires authentication; public pages are deliberate.
- [ ] Authorization on the page AND on buttons, processes and menu entries. Hiding a menu entry is not security.
- [ ] Session State Protection on; items that carry keys are checksum protected; hidden items are value protected.
- [ ] Bind variables everywhere. No `&ITEM.` inside SQL or PL/SQL; dynamic SQL uses binds and `dbms_assert`.
- [ ] Output escaping on; columns with HTML use a template or `apex_escape`.
- [ ] Row-level rules (branch, company) enforced in views or VPD, not only in page items.
- [ ] Passwords hashed with salt; never stored or logged in clear.
- [ ] Parsing schema has only the privileges it needs; no DBA-type grants.
- [ ] Debugging off and Builder access restricted on live; session timeouts set.
- [ ] File upload: type and size limits.
- [ ] Credentials for external services in Web Credentials, not in code.

Report findings by severity with the concrete way to exploit each and the fix. Test only systems the user owns or is authorised to test.
