# Attack Pattern: Exposed `.git` Repository

## Overview
An **Exposed `.git` Repository** vulnerability occurs when a developer deploys a web application by copying the entire project directory—including the hidden `.git` folder—into a publicly accessible web root (such as `/var/www/html`). Because `.git` stores full commit histories, configuration files, and object snapshots, anyone who can access `/.git/` can reconstruct the application's source code and recover deleted secrets.

## How the Attack Works
1. **Discovery:** Attackers check for `/.git/HEAD` or `/.git/config` via web requests or directory brute-forcing.
2. **Dumping & Inspection:** If directory listing or direct object access is enabled, tools like `git-dumper` reconstruct the repository locally. Once cloned or dumped, an attacker inspects historical commits (`git log`, `git show`, or `git checkout`) to retrieve API keys, credentials, or sensitive files that were committed and later "deleted."

## Remediation
* **Block Web Access:** Configure the web server (Nginx/Apache) to deny all HTTP requests to any path matching `/.git`.
* **Clean Deployments:** Use CI/CD build artifacts or `git archive` so version control metadata is never pushed to production servers.
* **Rotate Secrets:** Never commit passwords or API keys to Git; if exposed, immediately revoke and rotate them rather than simply deleting the file in a new commit.
