# Working with Large, Real-World Databases

These assignments give you practice working with large, messy, real-world databases. The goal is to hone your SQL skills by developing strategies to iterate on queries rooted in high-level questions and that result in large tables with unexpected edge-cases in the data. For this we turn to Baseball statistics.

## Getting the Database

The [Boxball Project](https://github.com/droher/boxball) gives us access to a season level stats database called the baseball databank, which is based off the famous [Lahman Database](https://sabr.org/lahman-database/). The databases, and the DBMS (database management software) is managed and installed within a [Docker Container](https://www.docker.com/resources/what-container/).  Rather than installing an managing the DBMS, we can just worry about installing and managing Docker.

### Get and Install Docker

First you need Docker desktop:
*   [Docker for Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
*   [Docker for Mac](https://docs.docker.com/desktop/setup/install/mac-install/)


### Launching the Container

Make sure Docker Desktop app is running, then you use the terminal to run the following command and launch your container:
```bash
docker run --rm --name sqlite -d -p 8080:8080 -v ~/boxball/sqlite:/db doublewick/boxball:sqlite-latest
```
This first time you run this it will take a while. It has to download the container and the database. After that, it should launch pretty quickly. To stop the container you can run:

```bash
docker stop sqlite
```

There are ways of doing this within Docker Desktop as well. Feel free to explore that on your own. Whatever gets the container running is fine.

### Accessing the Database

With the container launched, you can access the database via your browser by directing it to:

```
localhost:8080
```

At that address you'll find a sqlite interface that lets you explore the database and run queries.
