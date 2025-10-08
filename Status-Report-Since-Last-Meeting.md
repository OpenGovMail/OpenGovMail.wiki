<html>
<head></head>
<body>
<h1>Progress Update – Silver</h1>
<p><strong>Date:</strong> 10/08/2025<br>
<strong>Prepared by:</strong> H.W.K.Aravinda and Maneesha Walisundera</p>
<hr>

<h2>Summary</h2>
<p>Our primary goal was to migrate saved emails into an SQLite database and have them accessed directly by the Mail Delivery Agent (MDA), since Dovecot does not support SQLite integration for reading emails and we needed greater control over email content such as attachments. To achieve this, we successfully developed a custom Go-based MDA from scratch. The next step was to streamline the process by separating init.sh into three scripts: setup.sh, start-silver.sh, and stop-silver.sh. The new workflow is: clone the repository, fill in silver.yaml, run setup.sh to generate all necessary files, use start-silver.sh to start containers, and stop-silver.sh to stop them.</p>
<p>In addition, we have implemented all core IMAP commands in the Go-IMAP server and written dedicated tests for each command, enabling modular testing and verification. We also plan to restructure the project into a more standard format for better maintainability and scalability.</p>
<hr>

<h2>✅ Completed Tasks</h2>

<h3>IMAP Server Development</h3>
<ul>
<li><strong><a href="https://github.com/LSFLK/silver/issues/82">Create IMAP server with basic mechanisms</a></strong> – Develop a custom IMAP server in Go to enable reading emails from an SQLite database, as Dovecot does not support this integration.</li>
<li><strong><a href="https://github.com/LSFLK/silver/issues/90">Separate the capabilities of IMAP into different files</a></strong> – Refactor the Go-IMAP server by separating capabilities into different files to improve readability, maintainability, and ease of debugging.</li>
<li><strong><a href="https://github.com/LSFLK/silver/issues/89">Add TLS for the Go-IMAP server</a></strong> – Add TLS support to the Go-IMAP server to ensure secure, encrypted email transmission.</li>
<li><strong><a href="https://github.com/LSFLK/silver/issues/110">Need to use port 993 for IMAPS</a></strong> – Add support for the IMAPS (port 993) protocol to the Go-IMAP server to enable secure connections from any Mail User Agent.</li>
<li><strong>Implemented all core IMAP commands</strong> – Including CAPABILITY, LOGIN, AUTHENTICATE, LIST, SELECT, EXAMINE, FETCH, SEARCH, STATUS, UID, IDLE, NAMESPACE, UNSELECT, APPEND, NOOP, LOGOUT, and STARTTLS.</li>
<li><strong>Test Commands Implemented</strong> – Independent test targets for each command, for example: CAPABILITY, NOOP, LOGIN, LOGOUT, APPEND, STARTTLS, AUTHENTICATE.</li>
</ul>

<h3>Containerization & Deployment</h3>
<ul>
<li><strong><a href="https://github.com/LSFLK/silver/issues/91">Create Dockerfile for Go-IMAP server</a></strong> – Create a Dockerfile and add the Go-IMAP server to the Docker network for integration with Docker Compose.</li>
</ul>

<h3>Authentication</h3>
<ul>
<li><strong><a href="https://github.com/LSFLK/silver/issues/88">Connect authentication with Thunder</a></strong> – Implement authentication in the Go-IMAP server by integrating it with Thunder authentication.</li>
</ul>

<h3>Database Migration</h3>
<ul>
<li><strong><a href="https://github.com/LSFLK/silver/issues/77">Move Maildir emails into SQLite database</a></strong> – Migrate emails from Maildir into a structured SQLite database to enable efficient querying, filtering, and future integrations while preserving existing data.</li>
<li><strong><a href="https://github.com/LSFLK/silver/issues/102">Remove dummy sample entries from the SQLite database</a></strong> – Ensure the Go-IMAP server starts with an empty database instead of containing dummy entries.</li>
</ul>

<h3>Bug Fixes & Cleanup</h3>
<ul>
<li><strong><a href="https://github.com/LSFLK/silver/issues/105">Retrieve message was not working</a></strong> – Fix the Go-IMAP server so Thunderbird can retrieve recent messages when clicking the "Get Messages" button.</li>
<li><strong><a href="https://github.com/LSFLK/silver/issues/108">Cleanup the Go-IMAP server</a></strong> – Replace hardcoded values in the Go-IMAP server with configurable values read from silver.yaml.</li>
<li><strong><a href="https://github.com/LSFLK/silver/issues/110">Enhance the fetch in Go-IMAP server</a></strong> – Fix BAD request errors in the Go-IMAP server to ensure consistent mail fetching across all mail clients, including Apple Mail.</li>
</ul>

<hr>
<h2>🚧 In Progress</h2>
<ul>
<li><strong>Implementation of Additional IMAP Commands</strong> – Developing remaining commands as per <a href="https://datatracker.ietf.org/doc/html/rfc3501">RFC 3501</a> specification, and writing dedicated test cases for each command. </li>
</ul>

<hr>
<h2>💬 Notes</h2>
<p>The Go-IMAP server is now feature-complete for the core commands and supports independent testing for each command. The next focus is restructuring the project for maintainability, expanding IMAP capabilities, and improving performance. All work is tracked through GitHub issues and linked progress updates.  
For reference, the current repository is available at: <a href="https://github.com/Aravinda-HWK/silver-mda">Silver-MDA</a></p>
</body>
</html>

## Improvement of current design of silver services.

### config changes 

Have separated config from all services.
We now have a folder called silver-config

```
├── silver-config
│   ├── data
│   ├── gen
│   └── static
```

- data will contain the letsencrypt certs and dkim keys.
- gen is for config files that differ from deployment to deployment. (anything in silver.yaml that changes behavior of services)
- static is for config files that don't change across deployments. 

The reasoning for splitting gen and static is we maintain a single source of truth for defaults, while gen can be regenerated, overridden, deleted as needed for each environment. 

Open to improvements here, most likely will evolve with silver.yaml.

Now the user interaction is clone repo -> fill silver.yaml  -> setup.sh (generates all `gen` files) -> start-silver.sh, stop-silver.sh.

Will update docs once task is complete.

## Improvements/Fixes

- Switch to the official images instead of custom ones where possible.
- Fix clamav bug that throttles cpu.
- Start using services in k8's 

