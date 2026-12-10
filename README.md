# E2MARS public media host

Serves **final, approved E2MARS videos only**, for platforms that must fetch a public HTTPS URL (Instagram, Threads).
Videos are never committed: a workflow downloads one approved file at publish time, checks its SHA-256 and deploys it as a GitHub Pages
**deployment artifact**. A later run with `clear=true` removes it. Drafts, source footage, credentials and the Driver promotion do not belong here.
