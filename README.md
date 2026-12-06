# Student-DB-Docker-App
A simple hands-on project to understand how 2-tier architecture works using Docker. 


### Setup
1. Clone the repo.
2. Run `docker-compose up --build`.
3. The app will prompt you to enter student details.

### My Learnings
- Containerizing a Python app.
- Linking a DB container with an App container via Docker Network.
- Using Docker Volumes for data persistence (so my data doesn't disappear).

## Commands used:
- Build: `docker build -t student-app .`
- Up: `docker-compose up`

### Application behavior and database requirements

- This is an interactive command-line application, not a web server. The menu supports adding students, viewing saved records, and exiting.
- The Python container requires a MySQL server reachable at the hostname `db`, with an existing `student_db` database. The application creates the `students` table automatically.
- The application retries failed database connections every five seconds. If it keeps waiting, check the database service, network, database name, and authentication settings.
- The Docker image can be built with `docker build -t student-app .`, but building it alone does not start MySQL. Run the application with interactive standard input and a database on the same Docker network.
- The Compose commands above require a Compose configuration; the standard Compose filenames could not be located at the repository root. Configure a database volume to retain records across container replacement.
- The current database connection uses hardcoded credentials. Use a dedicated database user and externalized credentials before deploying outside a local learning environment.
