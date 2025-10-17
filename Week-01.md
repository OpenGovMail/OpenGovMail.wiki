# Week 01 (Oct 13 – 19, 2025)

## Silver Mail System 📨

### ✅ Completed
1. Refactor Silver Config Structure([PR](https://github.com/LSFLK/silver/pull/115))
- Moved all config files to silver-config (adjusted folder structure as needed)
- Separated generated and static config files
- Added helper scripts: setup.sh, start-silver.sh, stop-silver.sh

2. Integrate Raven MDA into Silver([PR](https://github.com/LSFLK/silver/pull/120))
- Added a Docker service to pull and run the Raven MDA.
- Replaced LMTP delivery to Dovecot with `dbdelivery`, storing emails in SQLite (updated in subsequent PR).
- Developed a Python script to save each part of incoming emails into the database.

3. Switch Raven Delivery from `dbdelivery` to LMTP([PR](https://github.com/LSFLK/silver/pull/123))
- Updated Raven MDA to use LMTP instead of `dbdelivery`
- After implementing the delivery service in Raven, removed `dbdelivery` support, allowing any MTA to connect with Raven MDA

### ⚡ In Progress
1. Studying Minikube and Kubernetes
- Reviewed Minikube and Kubernetes documentation to understand container orchestration concepts.
- Planning to explore and adopt Kubernetes for future deployment and scaling of services.

2. Integrate Database with MTA
- Connected existing database tables (users, aliases, and domains) to the MTA (Postfix) to enable dynamic mail routing and delivery.

### 🧩 Next Steps

---

## Raven MDA 🦅

### ✅ Completed
1. Implement Delivery Service in Raven MDA([PR](https://github.com/LSFLK/raven/pull/54))
- Developed a Delivery service in Raven MDA
- Supporting both TCP and Unix socket connections, configurable per deployment.
- Integrated the Delivery service into the IMAP service within the same Docker setup to provide full MDA functionality.
- Wrote test cases for configuration parsing and Delivery service functionality.

2. Update Silver MDA for New Database Architecture([PR](https://github.com/LSFLK/raven/pull/64))
- Updated `sqlite.go` to initialize the database and all tables according to the new architecture.
- Modified all IMAP commands to work with the updated database schema.
- Updated the message parser and delivery service queries to match the new structure.
- Revised all test cases to reflect the changes in the database and IMAP logic.

3. Implement IMAP Commands and Test Cases
- Implemented the following IMAP commands: LSUB([PR](https://github.com/LSFLK/raven/pull/49)), STATUS([PR](https://github.com/LSFLK/raven/pull/50)), APPEND([PR](https://github.com/LSFLK/raven/pull/52)), CHECK([PR](https://github.com/LSFLK/raven/pull/65)), CLOSE([PR](https://github.com/LSFLK/raven/pull/66)), EXPUNGE([PR](https://github.com/LSFLK/raven/pull/67)), SEARCH([PR](https://github.com/LSFLK/raven/pull/68)), and FETCH([PR](https://github.com/LSFLK/raven/pull/69)).
- Developed test cases to verify correct functionality for each command.

### ⚡ In Progress
1. Began implementation of JMAP in Raven.
2. Fixing bugs in the existing IMAP implementation.
3. Completing writing test cases for Raven’s IMAP functionality.
4. Reviewing and refining the current database architecture, focusing on improvements such as normalization and indexing.

### 🧩 Next Steps
1. Plan IMAP-to-JMAP Translation
- With the JMAP boilerplate integrated into Raven, explore and design a method to translate IMAP commands into equivalent JMAP operations.
