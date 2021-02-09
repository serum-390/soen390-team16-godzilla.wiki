This page describes how you can get your local PostgreSQL database up and
running in a Docker container, along with the PGAdmin web dashboard for managing
your local database and visualizing your data.

***NOTE: The local DB should only be used for dev/testing - when your postgres
container dies, all your data will be gone. Also we are exposing the username
and password in this wiki page. Just use this DB for developing the app and
running tests.***

```bash
# In root directory of project:

# Spin up Postgres and PGAdmin tool
docker-compose up -d  # => postgres will listen on port 5432, pgadmin on http://localhost:3500/

# Build the project with Maven
mvn clean package

# Run the app
java -jar target/godzilla-*.jar

# Or just spin up Spring directly:
mvn clean spring-boot:run
```

**To login to pgadmin:**

*email:* `admin@admin.org` \
*password:* `admin123`

**To connect pgadmin to postgres:**
In left menu > right click "Servers" > Create > Server > name it something > go to "Connection" tab and fill in the following fields:

*hostname:* `postgres` \
*port:* `5432`         \
*username:* `admin`    \
*password:* `admin123` \
*Check the "save password" box to avoid reentering credentials*

FYI, you will have to re-add the server if you remove your containers with:

```bash
docker-compose down
```

If you want to keep your data and just temporarily stop your containers:

```bash
# Stop containers (without killing them completely)
docker-compose stop

# Start containers previously stopped
docker-compose start
```
