---
isCurrent: true
needsUpdating: true
competency:
  - ICTICT213
---

# Overview

You will provision a Docker environment containing a PHP web server, a MariaDB database, and a database management tool (phpMyAdmin), configure them to work together, and ensure that data is handled correctly through networking and volumes.

# Technical Requirements

Using docker-compose, you must create a multi-service environment according to the following specifications:

## Services Definition

All containers created by your compose file must be prefixed with CertIII- (e.g., container_name: CertIII-web-server).

| Service                     | Image                           | External Port (Host) | Internal Port (Container) | Description                                              |
| --------------------------- | ------------------------------- | -------------------- | ------------------------- | -------------------------------------------------------- |
| Web Service                 | php:8.2-apache                  | 8080                 | 80                        | Main web server hosting PHP application.                 |
| Database Service            | mariadb:latest                  | N/A                  | 3306                      | Backend database storage. No host port mapping required. |
| Database Management Service | phpmyadmin                      | 8081                 | 80                        | Web interface linked to the MariaDB service.             |


### Network Connectivity

Define two custom bridge networks to isolate the database traffic:

- public-network: For front-facing services.
- private-network: For backend database communication.

Service Network Assignments:

- PHP Web Server: Must be connected to both public-network and private-network.
- phpMyAdmin: Must be connected to both public-network and private-network.
- MariaDB: Must be connected only to the private-network.

### Data Persistence (Volumes)

- The database must not lose its data if the container is stopped or deleted.
- Map a named volume to the MariaDB data directory: /var/lib/mysql.

### Environment Variables

- Configure the database credentials within the docker-compose.yml file.
- MariaDB: Set MARIADB_ROOT_PASSWORD, MARIADB_DATABASE, MARIADB_USER, and MARIADB_PASSWORD.
- phpMyAdmin: Set PMA_HOST to point to the MariaDB service name so it can connect automatically.

## Submission Requirements

| Requirement Item     | Description & Details                                                                                                                     | Assessment Type    |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| Docker Configuration | All configuration files (e.g., docker-compose.yml, Dockerfile) must be pushed to a repository on GitHub.com.                              | Digital Submission |
| README.md            | Must include startup instructions, verification steps, software/license list, and outstanding issues.                                     | Digital Submission |
| Docker Startup       | Instructor will observe the output of `docker-compose up -d`.                                                                             | Observation        |
| Container Status     | Instructor will observe docker ps ensuring all three containers are running with the CertIII- prefix.                                     | Observation        |
| Web Interface        | Instructor will observe a browser window showing the logged-in phpMyAdmin page.                                                           | Observation        |
| Git Commit History   | Evidence of an iterative workflow via multiple commits (e.g., initial setup, networking, volumes).<br><br>Verification of work completed. | Digital Audit      |
| Hardware             | Evidence of understanding internal and external hardware peripherals                                                                      | Online Quiz        |

  
