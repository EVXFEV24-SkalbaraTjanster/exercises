# Övningar - Vecka 2

Välkommen till vecka 2! Den här veckan ska vi jobba praktiskt med Docker. Övningarna är uppdelade i tre delar: grundläggande Docker-kommandon, Dockerfile, och Docker Compose.

**Tips:** Börja från början och jobba dig igenom övningarna i ordning. De blir gradvis svårare och bygger på varandra. Varje övning bör ta 5-30 minuter.

---

## Del 1: Docker Introduktion

I den här delen får du öva på grundläggande Docker-kommandon och koncept. Du kommer köra färdiga images, jobba med containers, portar, volymer och miljövariabler.

### Övning 1: Hello Docker

**Mål:** Bekanta dig med grundläggande Docker-kommandon och verifiera att Docker fungerar på din maskin.

**Instruktioner:**

1. Kör `hello-world`-containern från Docker Hub
2. Lista alla images på din dator
3. Lista alla containers (både körande och stoppade)
4. Ta bort `hello-world`-containern
5. Ta bort `hello-world`-imagen

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd <code>docker run</code> för att köra en container</li>
    <li><code>docker images</code> listar alla images</li>
    <li><code>docker ps -a</code> visar alla containers</li>
    <li><code>docker rm</code> tar bort en container (behöver container ID eller namn)</li>
    <li><code>docker rmi</code> tar bort en image</li>
  </ul>
</details>

**Exempel output:**

```bash
$ docker run hello-world
Hello from Docker!
This message shows that your installation appears to be working correctly.

$ docker images
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
hello-world   latest    feb5d9fea6a5   2 years ago    13.3kB

$ docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED         STATUS                     NAMES
9f8c6a7d1e3b   hello-world   "/hello"   2 minutes ago   Exited (0) 2 minutes ago   happy_euler

$ docker rm 9f8c6a7d1e3b
9f8c6a7d1e3b

$ docker rmi hello-world
Untagged: hello-world:latest
```

---

### Övning 2: Nginx Webserver

**Mål:** Lär dig köra en webserver i en container och förstå port mapping.

**Instruktioner:**

1. Starta en Nginx-container i bakgrunden
2. Ge containern namnet "my-nginx"
3. Mappa port 8080 på din dator till port 80 i containern
4. Verifiera att Nginx körs genom att öppna `http://localhost:8080` i din webbläsare
5. Visa loggarna från Nginx-containern
6. Stoppa containern
7. Starta den igen
8. Ta slutligen bort containern

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>-d</code> flaggan kör containern i bakgrunden (detached mode)</li>
    <li><code>--name</code> ger containern ett eget namn</li>
    <li><code>-p HOST:CONTAINER</code> mappar portar</li>
    <li><code>docker logs</code> visar output från containern</li>
    <li><code>docker stop</code> stoppar en container</li>
    <li><code>docker start</code> startar en stoppad container</li>
  </ul>
</details>

**Exempel struktur:**

```bash
$ docker run -d --name my-nginx -p 8080:80 nginx
$ curl http://localhost:8080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...

$ docker logs my-nginx
/docker-entrypoint.sh: Configuration complete; ready for start up
...

$ docker stop my-nginx
$ docker start my-nginx
$ docker rm -f my-nginx
```

---

### Övning 3: PostgreSQL med Persistent Data

**Mål:** Förstå hur volymer fungerar och varför de behövs för att spara data.

**Instruktioner:**

1. Starta en PostgreSQL 15-container med följande konfiguration:
   - Namn: "my-postgres"
   - Port: 5432:5432
   - Miljövariabel POSTGRES_PASSWORD: "secret123"
   - Miljövariabel POSTGRES_DB: "testdb"
   - Volume: "pgdata" mappat till `/var/lib/postgresql/data`
2. Anslut till databasen och skapa en tabell med lite data
3. Stoppa och ta bort containern (men INTE volymen)
4. Starta en ny PostgreSQL-container med samma volume
5. Verifiera att din data finns kvar

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>-e</code> flaggan sätter miljövariabler</li>
    <li><code>-v volume_name:/path</code> skapar en named volume</li>
    <li><code>docker exec -it container_name psql -U postgres -d testdb</code> öppnar psql</li>
    <li>I psql: <code>CREATE TABLE test (id INT, name VARCHAR(50));</code></li>
    <li><code>docker rm</code> tar bort containern men inte volymen</li>
    <li><code>docker volume ls</code> listar alla volymer</li>
  </ul>
</details>

**Exempel struktur:**

```bash
$ docker run -d --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=secret123 \
  -e POSTGRES_DB=testdb \
  -v pgdata:/var/lib/postgresql/data \
  postgres:15

$ docker exec -it my-postgres psql -U postgres -d testdb
testdb=# CREATE TABLE test (id INT, name VARCHAR(50));
testdb=# INSERT INTO test VALUES (1, 'Docker är awesome!');
testdb=# SELECT * FROM test;
 id |        name         
----+--------------------
  1 | Docker är awesome!
testdb=# \q

$ docker stop my-postgres
$ docker rm my-postgres

$ docker run -d --name my-postgres-2 \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=secret123 \
  -e POSTGRES_DB=testdb \
  -v pgdata:/var/lib/postgresql/data \
  postgres:15

$ docker exec -it my-postgres-2 psql -U postgres -d testdb
testdb=# SELECT * FROM test;
 id |        name         
----+--------------------
  1 | Docker är awesome!
```

---

### Övning 4: Flera Containers och Networking

**Mål:** Förstå hur containers kommunicerar med varandra via nätverk.

**Instruktioner:**

1. Skapa ett custom Docker-nätverk som heter "my-network"
2. Starta en Redis-container ansluten till detta nätverk med namnet "redis-server"
3. Starta en Alpine Linux-container ansluten till samma nätverk
4. Från Alpine-containern, testa att pinga Redis-containern med namnet "redis-server"
5. Installera redis-tools i Alpine och koppla upp dig mot Redis
6. Sätt och hämta ett värde i Redis

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>docker network create</code> skapar ett nätverk</li>
    <li><code>--network</code> flaggan ansluter en container till ett nätverk</li>
    <li>Containers i samma nätverk kan nå varandra via container-namn</li>
    <li>I Alpine: <code>apk add redis</code> installerar redis-tools</li>
    <li><code>redis-cli -h redis-server</code> kopplar till Redis</li>
    <li>I redis-cli: <code>SET key value</code> och <code>GET key</code></li>
  </ul>
</details>

**Exempel struktur:**

```bash
$ docker network create my-network

$ docker run -d --name redis-server --network my-network redis:7-alpine

$ docker run -it --rm --network my-network alpine sh
# Nu är du inne i Alpine-containern

/ # ping -c 3 redis-server
PING redis-server (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: seq=0 ttl=64 time=0.123 ms
...

/ # apk add redis
/ # redis-cli -h redis-server
redis-server:6379> SET mykey "Hello from Docker networking!"
OK
redis-server:6379> GET mykey
"Hello from Docker networking!"
redis-server:6379> exit

/ # exit
```

---

### Övning 5: Environment Variables och Konfiguration

**Mål:** Lär dig använda miljövariabler för att konfigurera containers.

**Instruktioner:**

1. Starta en PostgreSQL-container med custom-konfiguration:
   - Skapa en egen användare (inte postgres)
   - Skapa en egen databas
   - Sätt ett eget lösenord
2. Starta en andra PostgreSQL-container på en annan port med annan konfiguration
3. Verifiera att båda körs med sina egna konfigurationer genom att ansluta till dem

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>POSTGRES_USER</code> sätter användarnamn</li>
    <li><code>POSTGRES_PASSWORD</code> sätter lösenord (required!)</li>
    <li><code>POSTGRES_DB</code> skapar en databas</li>
    <li>Använd olika host-portar för att köra flera PostgreSQL-containers samtidigt</li>
    <li><code>docker exec -it container psql -U username -d dbname</code></li>
  </ul>
</details>

**Exempel struktur:**

```bash
$ docker run -d --name pg-dev \
  -p 5432:5432 \
  -e POSTGRES_USER=devuser \
  -e POSTGRES_PASSWORD=devpass \
  -e POSTGRES_DB=devdb \
  postgres:15-alpine

$ docker run -d --name pg-test \
  -p 5433:5432 \
  -e POSTGRES_USER=testuser \
  -e POSTGRES_PASSWORD=testpass \
  -e POSTGRES_DB=testdb \
  postgres:15-alpine

$ docker exec -it pg-dev psql -U devuser -d devdb
devdb=> SELECT current_database(), current_user;
 current_database | current_user 
------------------+--------------
 devdb           | devuser
devdb=> \q

$ docker exec -it pg-test psql -U testuser -d testdb
testdb=> SELECT current_database(), current_user;
 current_database | current_user 
------------------+--------------
 testdb          | testuser
```

---

### Övning 6: Inspektera och Debugga Containers

**Mål:** Lär dig använda verktyg för att inspektera och felsöka containers.

**Instruktioner:**

1. Starta en Nginx-container
2. Använd `docker inspect` för att se detaljerad information om containern
3. Hitta containerns IP-adress i outputen
4. Öppna en shell i den körande containern
5. Utforska filsystemet - hitta Nginx-konfigfilen
6. Visa innehållet i default HTML-filen som Nginx serverar
7. Ändra HTML-filen och verifiera att ändringen syns när du besöker sidan

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>docker inspect</code> ger JSON med all info om en container</li>
    <li>IP-adressen finns under <code>.NetworkSettings.IPAddress</code></li>
    <li><code>docker exec -it container sh</code> öppnar en shell</li>
    <li>Nginx config finns i <code>/etc/nginx/</code></li>
    <li>Default HTML är <code>/usr/share/nginx/html/index.html</code></li>
    <li>I containern kan du använda <code>echo "text" > fil</code> för att skriva</li>
  </ul>
</details>

**Exempel struktur:**

```bash
$ docker run -d --name nginx-debug -p 8080:80 nginx:alpine

$ docker inspect nginx-debug | grep IPAddress
            "IPAddress": "172.17.0.2",

$ docker exec -it nginx-debug sh

/ # cat /usr/share/nginx/html/index.html
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...

/ # echo "<h1>Jag ändrade den här filen!</h1>" > /usr/share/nginx/html/index.html
/ # exit

$ curl http://localhost:8080
<h1>Jag ändrade den här filen!</h1>
```

---

### Övning 7: Container Resources och Logs

**Mål:** Förstå hur man övervakar och begränsar container-resurser.

**Instruktioner:**

1. Starta en Nginx-container med resursbegränsningar:
   - Begränsa minne till 100MB
   - Begränsa CPU till 0.5 (50% av en CPU)
2. Visa live-statistik för containern
3. Generera lite trafik till Nginx
4. Följ loggarna i realtid
5. Exportera loggarna till en fil på din dator

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>--memory</code> eller <code>-m</code> begränsar minne</li>
    <li><code>--cpus</code> begränsar CPU-användning</li>
    <li><code>docker stats</code> visar live-statistik</li>
    <li><code>docker logs -f</code> följer loggar i realtid</li>
    <li>Använd <code>curl</code> eller webbläsare för att generera requests</li>
    <li><code>docker logs container > file.log</code> sparar loggar</li>
  </ul>
</details>

**Exempel struktur:**

```bash
$ docker run -d --name nginx-limited \
  --memory="100m" \
  --cpus="0.5" \
  -p 8080:80 \
  nginx:alpine

$ docker stats nginx-limited
CONTAINER ID   NAME            CPU %     MEM USAGE / LIMIT   MEM %     NET I/O
abc123def456   nginx-limited   0.01%     3.5MiB / 100MiB     3.50%     876B / 0B

# I en annan terminal
$ for i in {1..100}; do curl -s http://localhost:8080 > /dev/null; done

$ docker logs -f nginx-limited
172.17.0.1 - - [18/Oct/2024:12:30:45 +0000] "GET / HTTP/1.1" 200 615
172.17.0.1 - - [18/Oct/2024:12:30:45 +0000] "GET / HTTP/1.1" 200 615
...

$ docker logs nginx-limited > nginx-logs.txt
$ cat nginx-logs.txt
```

---

### Övning 8: Cleanup och Best Practices

**Mål:** Lär dig städa upp efter dig och undvika att fylla disken med gamla containers och images.

**Instruktioner:**

1. Lista alla containers (körande och stoppade) på ditt system
2. Stoppa alla körande containers
3. Ta bort alla stoppade containers
4. Lista alla images
5. Ta bort alla oanvända images
6. Lista alla volymer
7. Ta bort alla oanvända volymer
8. Använd ett enda kommando för att rensa allt oanvänt

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>docker ps -a</code> listar alla containers</li>
    <li><code>docker stop $(docker ps -q)</code> stoppar alla körande</li>
    <li><code>docker container prune</code> tar bort stoppade containers</li>
    <li><code>docker image prune</code> tar bort oanvända images</li>
    <li><code>docker volume prune</code> tar bort oanvända volymer</li>
    <li><code>docker system prune -a</code> rensar allt!</li>
    <li>Var försiktig med <code>-a</code> flaggan - den tar bort ALLT oanvänt</li>
  </ul>
</details>

**Exempel struktur:**

```bash
$ docker ps -a
CONTAINER ID   IMAGE     COMMAND   STATUS
abc123         nginx     ...       Up 2 hours
def456         redis     ...       Exited (0) 1 hour ago

$ docker stop $(docker ps -q)
abc123

$ docker container prune
WARNING! This will remove all stopped containers.
Are you sure you want to continue? [y/N] y
Deleted Containers:
def456
Total reclaimed space: 12.3kB

$ docker images
REPOSITORY   TAG       IMAGE ID       SIZE
nginx        alpine    abc123def      40MB
postgres     15        def456abc      200MB

$ docker image prune -a
WARNING! This will remove all images without at least one container associated to them.
Are you sure you want to continue? [y/N] y

$ docker volume ls
DRIVER    VOLUME NAME
local     pgdata

$ docker volume prune

$ docker system prune -a --volumes
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all volumes not used by at least one container
  - all images without at least one container associated to them
  - all build cache
Are you sure you want to continue? [y/N]
```

---

## Del 2: Dockerfile

Nu ska vi lära oss skapa egna Docker images med Dockerfile. Du kommer bygga images för olika typer av applikationer och lära dig best practices.

### Övning 1: Din Första Dockerfile

**Mål:** Skapa en enkel Dockerfile och bygg din första egen image.

**Instruktioner:**

1. Skapa en mapp för projektet
2. Skapa en fil som heter `Dockerfile` (exakt så, inget filsuffix)
3. Skriv en Dockerfile som:
   - Använder `alpine:latest` som bas
   - Kör kommandot `echo "Hello from my own image!"` när containern startar
4. Bygg imagen med taggen "my-first-image:1.0"
5. Kör en container från din image och verifiera att den skriver ut meddelandet

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>FROM</code> specificerar bas-imagen</li>
    <li><code>CMD</code> specificerar vad som ska köras när containern startar</li>
    <li>Använd array-syntax för CMD: <code>["echo", "text"]</code></li>
    <li><code>docker build -t name:tag .</code> bygger imagen (glöm inte punkten!)</li>
    <li><code>docker run</code> för att testa</li>
  </ul>
</details>

**Exempel struktur:**

```dockerfile
FROM alpine:latest
CMD ["echo", "Hello from my own image!"]
```

```bash
$ docker build -t my-first-image:1.0 .
[+] Building 2.3s (5/5) FINISHED
...

$ docker images | grep my-first-image
my-first-image   1.0       abc123def456   10 seconds ago   7.33MB

$ docker run my-first-image:1.0
Hello from my own image!
```

---

### Övning 2: Web Server Image

**Mål:** Bygg en egen Nginx image med custom HTML.

**Instruktioner:**

1. Skapa en mapp för projektet
2. Skapa en `index.html` med lite eget innehåll
3. Skriv en Dockerfile som:
   - Använder `nginx:alpine` som bas
   - Kopierar din `index.html` till `/usr/share/nginx/html/`
   - Exponerar port 80
4. Bygg imagen
5. Kör en container och verifiera att din HTML visas

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>COPY källa destination</code> kopierar filer</li>
    <li><code>EXPOSE port</code> dokumenterar vilken port som används</li>
    <li>Nginx serverar filer från <code>/usr/share/nginx/html/</code></li>
    <li>Kom ihåg att mappa porten när du kör: <code>-p 8080:80</code></li>
  </ul>
</details>

**Exempel struktur:**

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Min Custom Nginx</title>
</head>
<body>
    <h1>Detta är min egen Docker image!</h1>
    <p>Byggt med Dockerfile.</p>
</body>
</html>
```

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

```bash
$ docker build -t my-nginx:1.0 .
$ docker run -d -p 8080:80 my-nginx:1.0
$ curl http://localhost:8080
<!DOCTYPE html>
<html>
...
```

---

### Övning 3: Spring Boot Web App

**Mål:** Dockerisera en enkel Spring Boot-applikation.

**Instruktioner:**

1. Skapa följande filer:
   - `Application.java` - En enkel Spring Boot-app
   - `pom.xml` - Maven dependencies
   - `Dockerfile`
2. Dockerfile ska:
   - Använda `eclipse-temurin:17-jdk-alpine` som bas
   - Sätta working directory till `/app`
   - Kopiera pom.xml och ladda ner dependencies
   - Kopiera source-koden och bygga applikationen
   - Exponera port 8080
   - Starta Spring Boot-appen
3. Bygg och testa

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>WORKDIR /app</code> sätter arbetsmappen</li>
    <li><code>RUN ./mvnw dependency:go-offline</code> laddar ner dependencies</li>
    <li>Kopiera pom.xml först för bättre caching</li>
    <li>Spring Boot kör default på port 8080</li>
    <li><code>CMD ["java", "-jar", "target/app.jar"]</code> startar appen</li>
    <li>Överväg att använda Maven Wrapper (mvnw) för portabilitet</li>
  </ul>
</details>

**Exempel struktur:**

```java
// src/main/java/com/example/demo/Application.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.HashMap;
import java.util.Map;

@SpringBootApplication
@RestController
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/")
    public String hello() {
        return "<h1>Hello from Spring Boot in Docker! ☕🐳</h1>";
    }

    @GetMapping("/health")
    public Map<String, String> health() {
        Map<String, String> response = new HashMap<>();
        response.put("status", "healthy");
        return response;
    }
}
```

```xml
<!-- pom.xml -->





<?xml version="1.0" encoding="UTF-8"?>





<project
  xmlns="http://maven.apache.org/POM/4.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd"
>
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.0</version>
    <relativePath />
  </parent>

  <groupId>com.example</groupId>
  <artifactId>demo</artifactId>
  <version>1.0.0</version>
  <name>demo</name>

  <properties>
    <java.version>17</java.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
    <finalName>app</finalName>
  </build>
</project>
```

```dockerfile
FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app

# Kopiera Maven wrapper och pom.xml först (caching!)
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./

# Ladda ner dependencies (cachas om pom.xml inte ändrats)
RUN ./mvnw dependency:go-offline

# Kopiera source-koden
COPY src ./src

# Bygg applikationen
RUN ./mvnw package -DskipTests

EXPOSE 8080

CMD ["java", "-jar", "target/app.jar"]
```

```bash
$ docker build -t spring-app:1.0 .
$ docker run -d -p 8080:8080 spring-app:1.0
$ curl http://localhost:8080
<h1>Hello from Spring Boot in Docker! ☕🐳</h1>
```

---

### Övning 4: Layer Caching och Optimering

**Mål:** Förstå hur Docker layer caching fungerar och optimera build-tiden.

**Instruktioner:**

1. Utgå från Spring Boot-appen i föregående övning
2. Bygg imagen och notera build-tiden
3. Ändra något i `Application.java` (lägg till en ny endpoint)
4. Bygg igen och notera att endast de senare layers byggs om
5. Nu ändra ordningen så dependencies laddas ner EFTER koden kopieras
6. Bygg igen och se att allt måste byggas om varje gång du ändrar koden
7. Återställ till korrekt ordning

<details>
  <summary>Hints</summary>
  <ul>
    <li>Docker cachar varje layer och återanvänder om inget ändrats</li>
    <li>När ett layer ändras måste alla efterföljande layers byggas om</li>
    <li>Saker som ändras sällan (dependencies) bör kopieras före saker som ändras ofta (kod)</li>
    <li>Använd <code>--no-cache</code> för att tvinga full rebuild</li>
    <li><code>time docker build</code> mäter build-tid</li>
  </ul>
</details>

**Exempel struktur:**

```dockerfile
# DÅLIG ORDNING - dependencies laddas om varje gång
FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY . .                              # Kopierar ALLT först
RUN ./mvnw package -DskipTests        # Byggs om vid varje kodändring
CMD ["java", "-jar", "target/app.jar"]

# BRA ORDNING - dependencies cachas
FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./                  # Kopiera bara build-filer
RUN ./mvnw dependency:go-offline      # Cachas om pom.xml inte ändrats
COPY src ./src                        # Kopiera kod sist
RUN ./mvnw package -DskipTests
CMD ["java", "-jar", "target/app.jar"]
```

**Förväntad output:**

```bash
# Första bygget
$ time docker build -t spring-app:test .
real    1m45.234s

# Ändra Application.java, bygg igen med bra ordning
$ time docker build -t spring-app:test .
real    0m15.123s  # Mycket snabbare! Dependencies cachade

# Ändra Application.java, bygg igen med dålig ordning
$ time docker build -t spring-app:bad .
real    1m42.567s  # Lika långsamt varje gång
```

---

### Övning 5: Multi-stage Build

**Mål:** Skapa en liten, säker image med multi-stage build.

**Instruktioner:**

1. Skapa en Spring Boot-applikation
2. Skriv en multi-stage Dockerfile med två stages:
   - **Build stage**: Kompilerar applikationen med Maven och alla build-tools
   - **Runtime stage**: Kör applikationen med bara JRE i en minimal image
3. Jämför storleken på en single-stage vs multi-stage image

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd <code>FROM image AS stage-name</code> för att namnge stages</li>
    <li><code>COPY --from=stage-name</code> kopierar från ett tidigare stage</li>
    <li>För Java: använd <code>eclipse-temurin:17-jdk</code> för build, <code>eclipse-temurin:17-jre-alpine</code> för runtime</li>
    <li><code>docker images</code> visar storleken</li>
    <li>Multi-stage builds kan minska image-storleken med 60-80%</li>
  </ul>
</details>

**Exempel struktur:**

```java
// src/main/java/com/example/demo/Application.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/")
    public String hello() {
        return "Hello from Spring Boot in Docker!";
    }
}
```

```dockerfile
# ========================================
# Stage 1: BUILD
# ========================================
FROM eclipse-temurin:17-jdk-alpine AS builder

WORKDIR /build

# Kopiera Maven wrapper och dependencies
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline

# Kopiera och bygg applikationen
COPY src ./src
RUN ./mvnw package -DskipTests

# ========================================
# Stage 2: RUNTIME
# ========================================
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Kopiera bara den kompilerade JAR-filen från build stage
COPY --from=builder /build/target/app.jar .

# Skapa en non-root användare för säkerhet
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

```bash
$ docker build -t spring-app:multi-stage .

# Jämför storleken
$ docker images | grep spring-app
spring-app   multi-stage   abc123   2 mins ago   180MB
spring-app   single-stage  def456   5 mins ago   520MB

# Multi-stage är 65% mindre! 🎉
```

---

### Övning 6: Environment Variables och ARG

**Mål:** Lär dig använda ARG och ENV för flexibla images.

**Instruktioner:**

1. Skapa en Dockerfile som använder både ARG och ENV
2. ARG ska användas för att välja vilken version av Java som ska användas
3. ENV ska sätta miljövariabler som används vid runtime
4. Bygg imagen med olika build arguments
5. Kör containern med olika environment variables

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>ARG VARIABLE=default</code> definierar build-time variable</li>
    <li><code>ENV VARIABLE=value</code> definierar runtime variable</li>
    <li><code>--build-arg VARIABLE=value</code> sätter ARG vid build</li>
    <li><code>-e VARIABLE=value</code> sätter ENV när containern körs</li>
    <li>ARG kan användas för att parametrisera FROM</li>
  </ul>
</details>

**Exempel struktur:**

```dockerfile
# ARG före FROM för att parametrisera bas-imagen
ARG JAVA_VERSION=17

FROM eclipse-temurin:${JAVA_VERSION}-jre-alpine

WORKDIR /app

# ARG för build-tid
ARG BUILD_DATE
ARG VERSION=1.0.0

# ENV för runtime
ENV SPRING_PROFILES_ACTIVE=production
ENV SERVER_PORT=8080
ENV JAVA_OPTS="-Xmx512m -Xms256m"

# Labels med ARG-värden
LABEL build_date=${BUILD_DATE}
LABEL version=${VERSION}
LABEL java_version=${JAVA_VERSION}

COPY target/app.jar .

EXPOSE ${SERVER_PORT}

CMD ["sh", "-c", "java ${JAVA_OPTS} -jar app.jar"]
```

```bash
# Bygg med default värden
$ docker build -t spring-app:latest .

# Bygg med custom Java version
$ docker build --build-arg JAVA_VERSION=21 -t spring-app:java21 .

# Bygg med version och datum
$ docker build \
  --build-arg VERSION=2.0.0 \
  --build-arg BUILD_DATE=$(date -u +"%Y-%m-%dT%H:%M:%SZ") \
  -t spring-app:2.0.0 .

# Kör med custom environment
$ docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=development \
  -e JAVA_OPTS="-Xmx1g -Xms512m" \
  spring-app:2.0.0
```

---

### Övning 7: .dockerignore och Optimering

**Mål:** Använd .dockerignore för att minska image-storlek och build-tid.

**Instruktioner:**

1. Skapa ett Maven-projekt med:
   - pom.xml
   - target/ (kompilerad kod)
   - .git/ mapp
   - README.md, .env, och andra filer
2. Bygg en image UTAN .dockerignore och notera storleken
3. Skapa en .dockerignore som exkluderar onödiga filer
4. Bygg igen och jämför storlek och build-tid

<details>
  <summary>Hints</summary>
  <ul>
    <li>.dockerignore fungerar som .gitignore</li>
    <li>Exkludera: target/, .git/, .env, *.md, test/, etc.</li>
    <li>Build context är allt som skickas till Docker daemon</li>
    <li>Mindre build context = snabbare builds</li>
    <li>Patterns: <code>*.log</code>, <code>**/temp</code>, <code>!important.txt</code></li>
  </ul>
</details>

**Exempel struktur:**

```
# .dockerignore
target/
.git/
.gitignore
.env
.env.*
*.md
*.log
.mvn/wrapper/maven-wrapper.jar
test/
.idea/
.vscode/
*.iml
.DS_Store
```

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /build

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline

COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /build/target/app.jar .
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

```bash
# Utan .dockerignore
$ docker build -t spring-app:no-ignore .
Sending build context to Docker daemon  145.2MB
...

# Med .dockerignore
$ docker build -t spring-app:with-ignore .
Sending build context to Docker daemon  12.5MB  # Mycket mindre!
...
```

---

## Del 3: Docker Compose

Nu tar vi steget till multi-container applikationer med Docker Compose. Du kommer orkestrera flera services som jobbar tillsammans.

### Övning 1: Basic docker-compose.yml

**Mål:** Skapa din första docker-compose.yml och starta en multi-container setup.

**Instruktioner:**

1. Skapa en mapp för projektet
2. Skapa en `docker-compose.yml` som definierar två services:
   - En Nginx webserver (port 8080)
   - En Redis cache (port 6379)
3. Starta båda med ett kommando
4. Verifiera att båda körs
5. Stoppa och ta bort allt med ett kommando

<details>
  <summary>Hints</summary>
  <ul>
    <li>Börja med <code>version: '3.8'</code></li>
    <li>Definiera services under <code>services:</code></li>
    <li>Varje service behöver minst <code>image:</code></li>
    <li><code>ports:</code> mappar portar (lista med "HOST:CONTAINER")</li>
    <li><code>docker-compose up</code> startar allt</li>
    <li><code>docker-compose ps</code> listar services</li>
    <li><code>docker-compose down</code> stoppar och tar bort</li>
  </ul>
</details>

**Exempel struktur:**

```yaml
version: "3.8"

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"

  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

**Förväntad output:**

```bash
$ docker-compose up -d
Creating network "myproject_default" with the default driver
Creating myproject_web_1   ... done
Creating myproject_cache_1 ... done

$ docker-compose ps
NAME                COMMAND                  SERVICE   STATUS      PORTS
myproject_web_1     "nginx -g 'daemon of…"   web       running     0.0.0.0:8080->80/tcp
myproject_cache_1   "redis-server"           cache     running     0.0.0.0:6379->6379/tcp

$ curl http://localhost:8080
<!DOCTYPE html>
<html>...

$ docker-compose down
Stopping myproject_cache_1 ... done
Stopping myproject_web_1   ... done
Removing myproject_cache_1 ... done
Removing myproject_web_1   ... done
Removing network myproject_default
```

---

### Övning 2: Spring Boot App med PostgreSQL

**Mål:** Skapa en fullständig web app stack med databas.

**Instruktioner:**

1. Skapa en enkel Spring Boot-app som connectar till PostgreSQL
2. Skriv en Dockerfile för Spring Boot-appen
3. Skapa en docker-compose.yml med:
   - Spring Boot-appen (bygg från Dockerfile)
   - PostgreSQL databas
4. Konfigurera Spring Boot att connecta till databasen via environment variables
5. Lägg till en volume för PostgreSQL så data sparas

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd Spring Data JPA för PostgreSQL</li>
    <li><code>build: .</code> bygger från Dockerfile</li>
    <li><code>depends_on:</code> specificerar start-ordning</li>
    <li><code>environment:</code> sätter miljövariabler</li>
    <li>Spring Boot når databasen på <code>jdbc:postgresql://db:5432/mydb</code> (service-namnet!)</li>
    <li><code>volumes:</code> definierar named volumes</li>
  </ul>
</details>

**Exempel struktur:**

```java
// src/main/java/com/example/demo/Application.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import javax.sql.DataSource;
import java.sql.Connection;
import java.util.HashMap;
import java.util.Map;

@SpringBootApplication
@RestController
public class Application {

    private final DataSource dataSource;

    public Application(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/")
    public String hello() {
        try (Connection conn = dataSource.getConnection()) {
            return "<h1>Connected to database! ✅</h1>";
        } catch (Exception e) {
            return "<h1>Database error: " + e.getMessage() + " ❌</h1>";
        }
    }
}
```

```xml
<!-- pom.xml - lägg till dessa dependencies -->
<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
  </dependency>
  <dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
  </dependency>
</dependencies>
```

```properties
# src/main/resources/application.properties
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/mydb}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:myuser}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:secret}
spring.jpa.hibernate.ddl-auto=update
```

```dockerfile
FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /build
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /build/target/app.jar .
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

```yaml
version: "3.8"

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/mydb
      SPRING_DATASOURCE_USERNAME: myuser
      SPRING_DATASOURCE_PASSWORD: secret123
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: secret123
      POSTGRES_DB: mydb
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

```bash
$ docker-compose up -d
$ curl http://localhost:8080
<h1>Connected to database! ✅</h1>
```

---

### Övning 3: Environment Variables med .env

**Mål:** Använd .env-filer för att hantera konfiguration säkert.

**Instruktioner:**

1. Utgå från Spring Boot+PostgreSQL setup i föregående övning
2. Skapa en `.env`-fil med alla secrets och konfiguration
3. Skapa en `.env.example` med dummy-värden
4. Uppdatera docker-compose.yml för att använda variabler från .env
5. Lägg till .env i .gitignore
6. Verifiera att allt funkar

<details>
  <summary>Hints</summary>
  <ul>
    <li>.env-filen läses automatiskt av docker-compose</li>
    <li>Referera till variabler med <code>${VARIABLE_NAME}</code></li>
    <li>Eller använd <code>env_file:</code> för att ladda i en service</li>
    <li>Format: <code>KEY=value</code> utan spaces runt =</li>
    <li>.env.example visar vilka variabler som behövs</li>
  </ul>
</details>

**Exempel struktur:**

```properties
# .env (lägg till i .gitignore!)
POSTGRES_USER=myuser
POSTGRES_PASSWORD=supersecret123
POSTGRES_DB=mydb

APP_PORT=8080
```

```properties
# .env.example (checka in i git)
POSTGRES_USER=your_username
POSTGRES_PASSWORD=your_password
POSTGRES_DB=your_database

APP_PORT=8080
```

```yaml
version: "3.8"

services:
  app:
    build: .
    ports:
      - "${APP_PORT}:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

```bash
# .gitignore
.env

# Setup för nytt team-medlem
$ cp .env.example .env
$ nano .env  # Fyll i riktiga värden
$ docker-compose up -d
```

---

### Övning 4: Development med Bind Mounts

**Mål:** Sätt upp en development-miljö med hot reload.

**Instruktioner:**

1. Utgå från Spring Boot-appen
2. Lägg till bind mounts i docker-compose.yml så kod-ändringar syns direkt
3. Konfigurera Spring Boot för development mode med Spring DevTools
4. Ändra något i koden och se att ändringen syns efter rebuild
5. Jämför dev-setup med prod-setup

<details>
  <summary>Hints</summary>
  <ul>
    <li>Bind mount syntax: <code>./local-path:/container-path</code></li>
    <li>Spring Boot DevTools ger automatisk restart vid ändringar</li>
    <li>Mappa <code>./target:/app</code> för att synka kompilerad kod</li>
    <li>Överväg att använda <code>docker-compose.override.yml</code> för dev</li>
    <li>I dev: exponera portar och debug, i prod: använd reverse proxy</li>
  </ul>
</details>

**Exempel struktur:**

```xml
<!-- Lägg till DevTools i pom.xml -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-devtools</artifactId>
  <scope>runtime</scope>
  <optional>true</optional>
</dependency>
```

```java
// src/main/java/com/example/demo/Application.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/")
    public String hello() {
        return "<h1>Hello from Spring Boot! Change me and rebuild! ✨</h1>";
    }
}
```

```dockerfile
# Dockerfile för development
FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app

# Installera Maven för live builds
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline

# Kopiera source
COPY src ./src

EXPOSE 8080

# Kör med Spring DevTools aktiverat
CMD ["./mvnw", "spring-boot:run"]
```

```yaml
# docker-compose.yml
version: "3.8"

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    volumes:
      # Bind mount för development
      - ./src:/app/src
      - ./pom.xml:/app/pom.xml
    environment:
      SPRING_PROFILES_ACTIVE: development
```

```bash
$ docker-compose up

# I en annan terminal, ändra Application.java
$ nano src/main/java/com/example/demo/Application.java
# Ändra texten i hello()

# Spring DevTools detekterar ändringen och startar om automatiskt
# Besök http://localhost:8080 - ändringen syns! 🎉
```

---

### Övning 5: Multi-Container Stack med Networking

**Mål:** Bygg en komplett stack med frontend, backend, databas och cache.

**Instruktioner:**

1. Skapa en docker-compose.yml med:
   - **Frontend**: Nginx som serverar static HTML
   - **Backend**: Spring Boot API
   - **Database**: PostgreSQL
   - **Cache**: Redis
2. Definiera två custom nätverk:
   - `frontend`: Nginx och Spring Boot
   - `backend`: Spring Boot, PostgreSQL och Redis
3. Verifiera att services kan kommunicera inom sina nätverk

<details>
  <summary>Hints</summary>
  <ul>
    <li>Definiera nätverk under <code>networks:</code></li>
    <li>Tilldela services till nätverk med <code>networks: [name1, name2]</code></li>
    <li>Services i samma nätverk når varandra via service-namn</li>
    <li>Services i olika nätverk kan INTE nå varandra</li>
    <li>En service kan vara i flera nätverk</li>
  </ul>
</details>

**Exempel struktur:**

```yaml
version: "3.8"

services:
  frontend:
    image: nginx:alpine
    ports:
      - "80:80"
    networks:
      - frontend

  backend:
    build: ./backend
    networks:
      - frontend
      - backend
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/mydb
      SPRING_DATASOURCE_USERNAME: myuser
      SPRING_DATASOURCE_PASSWORD: secret
      SPRING_REDIS_HOST: cache
      SPRING_REDIS_PORT: 6379
    depends_on:
      - db
      - cache

  db:
    image: postgres:15-alpine
    networks:
      - backend
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mydb
    volumes:
      - db-data:/var/lib/postgresql/data

  cache:
    image: redis:7-alpine
    networks:
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge

volumes:
  db-data:
```

**Förväntad output:**

```bash
$ docker-compose up -d

# Frontend kan nå backend
$ docker-compose exec frontend ping -c 1 backend
PING backend (172.20.0.3): 56 data bytes
64 bytes from 172.20.0.3: seq=0 ttl=64 time=0.123 ms

# Backend kan nå db och cache
$ docker-compose exec backend ping -c 1 db
$ docker-compose exec backend ping -c 1 cache

# Frontend kan INTE nå db (olika nätverk)
$ docker-compose exec frontend ping -c 1 db
ping: bad address 'db'  # ❌ Inte tillgänglig
```

---

### Övning 6: Health Checks och Depends On

**Mål:** Implementera health checks för att säkerställa att services är redo.

**Instruktioner:**

1. Utgå från en Spring Boot+PostgreSQL setup
2. Lägg till health checks för PostgreSQL
3. Konfigurera Spring Boot att vänta tills PostgreSQL är healthy
4. Använd Spring Boot Actuator för /actuator/health endpoint
5. Lägg till health check för Spring Boot

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>healthcheck:</code> definierar health check</li>
    <li><code>test:</code> kommando som ska köras</li>
    <li><code>interval:</code> hur ofta checken körs</li>
    <li><code>timeout:</code> max tid för check</li>
    <li><code>retries:</code> antal misslyckade försök innan unhealthy</li>
    <li>För postgres: <code>pg_isready -U user</code></li>
    <li><code>depends_on: service: condition: service_healthy</code></li>
    <li>Spring Boot Actuator exponerar <code>/actuator/health</code></li>
  </ul>
</details>

**Exempel struktur:**

```xml
<!-- Lägg till Actuator i pom.xml -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```properties
# application.properties
management.endpoints.web.exposure.include=health
management.endpoint.health.show-details=always
```

```java
// src/main/java/com/example/demo/Application.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/")
    public String hello() {
        return "<h1>App is running! 🚀</h1>";
    }
}
```

```yaml
version: "3.8"

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/mydb
      SPRING_DATASOURCE_USERNAME: myuser
      SPRING_DATASOURCE_PASSWORD: secret
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: [
        "CMD",
        "wget",
        "--no-verbose",
        "--tries=1",
        "--spider",
        "http://localhost:8080/actuator/health",
      ]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mydb
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U myuser"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  db-data:
```

```bash
$ docker-compose up -d

# Vänta lite och kolla status
$ docker-compose ps
NAME              STATUS                    HEALTH
project_app_1     Up 2 minutes             healthy
project_db_1      Up 2 minutes             healthy

# App startade inte förrän db var healthy! ✅
```

---

### Övning 7: Scaling och Load Balancing

**Mål:** Kör flera instanser av en service och använd Nginx som load balancer.

**Instruktioner:**

1. Skapa en enkel Spring Boot API som returnerar sitt hostname
2. Skapa en Nginx-konfiguration som load balancerar till Spring Boot
3. Skriv en docker-compose.yml utan port-mapping för Spring Boot (bara Nginx exponeras)
4. Starta 3 instanser av Spring Boot-appen
5. Verifiera att Nginx fördelar requests mellan dem

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>InetAddress.getLocalHost().getHostName()</code> i Java returnerar hostname</li>
    <li><code>--scale service=N</code> startar N instanser</li>
    <li>Ta bort <code>ports:</code> från Spring Boot - bara internt nätverk</li>
    <li>Nginx upstream-block: <code>upstream backend { server app:8080; }</code></li>
    <li>Docker Compose skapar automatiskt round-robin DNS för skalade services</li>
  </ul>
</details>

**Exempel struktur:**

```java
// src/main/java/com/example/demo/Application.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.net.InetAddress;

@SpringBootApplication
@RestController
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

    @GetMapping("/")
    public String hello() {
        try {
            String hostname = InetAddress.getLocalHost().getHostName();
            return String.format("<h1>Hello from %s! 🐳</h1>", hostname);
        } catch (Exception e) {
            return "<h1>Hello from unknown host! 🐳</h1>";
        }
    }
}
```

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    upstream backend {
        server app:8080;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

```yaml
version: "3.8"

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - app

  app:
    build: .
    # Ingen ports! Bara internt nätverk

volumes:
  {}
```

```bash
$ docker-compose up -d --scale app=3
Creating network "project_default" with the default driver
Creating project_app_1 ... done
Creating project_app_2 ... done
Creating project_app_3 ... done
Creating project_nginx_1 ... done

# Gör flera requests
$ for i in {1..6}; do curl -s http://localhost | grep Hello; done
<h1>Hello from project_app_1! 🐳</h1>
<h1>Hello from project_app_2! 🐳</h1>
<h1>Hello from project_app_3! 🐳</h1>
<h1>Hello from project_app_1! 🐳</h1>
<h1>Hello from project_app_2! 🐳</h1>
<h1>Hello from project_app_3! 🐳</h1>

# Round-robin load balancing funkar! 🎉
```

---

### Övning 8: Production-Ready Stack

**Mål:** Sätt ihop allt du lärt dig i en komplett, production-ready setup.

**Instruktioner:**

1. Skapa en fullständig stack med:
   - Nginx (reverse proxy och static files)
   - Spring Boot API (3 instanser)
   - PostgreSQL (med persistent volume)
   - Redis (för caching)
2. Implementera:
   - Health checks för alla services
   - Restart policies
   - Resource limits
   - Proper networking
   - .env för konfiguration
   - .dockerignore för effektiva builds
3. Dokumentera hur man startar och stoppar allt

<details>
  <summary>Hints</summary>
  <ul>
    <li><code>restart: unless-stopped</code> för produktion</li>
    <li><code>deploy: resources: limits:</code> begränsar resurser</li>
    <li>Separata nätverk för frontend och backend</li>
    <li>Exponera bara Nginx-porten utåt</li>
    <li>Använd named volumes för all persistent data</li>
    <li>Health checks för kritiska services</li>
    <li>Skapa en README.md med instruktioner</li>
  </ul>
</details>

**Exempel struktur:**

```yaml
version: "3.8"

services:
  nginx:
    image: nginx:alpine
    container_name: nginx-lb
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./static:/usr/share/nginx/html:ro
    depends_on:
      - app
    networks:
      - frontend
    restart: unless-stopped
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 128M

  app:
    build:
      context: ./app
      dockerfile: Dockerfile
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
      SPRING_REDIS_HOST: cache
      SPRING_REDIS_PORT: 6379
      JAVA_OPTS: "-Xmx512m -Xms256m"
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    networks:
      - frontend
      - backend
    restart: unless-stopped
    healthcheck:
      test: [
        "CMD",
        "wget",
        "--no-verbose",
        "--tries=1",
        "--spider",
        "http://localhost:8080/actuator/health",
      ]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 768M

  db:
    image: postgres:15-alpine
    container_name: postgres-db
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 1G

  cache:
    image: redis:7-alpine
    container_name: redis-cache
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data
    networks:
      - backend
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 256M

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge

volumes:
  postgres-data:
  redis-data:
```

```bash
# README.md instruktioner
$ cp .env.example .env
$ nano .env  # Fyll i credentials

# Starta allt
$ docker-compose up -d --scale app=3

# Kolla status
$ docker-compose ps

# Visa logs
$ docker-compose logs -f app

# Stoppa allt
$ docker-compose down

# Rensa helt (inkl. data)
$ docker-compose down -v
```

---

## Bonusuppgifter (Valfritt)

Vill du utmana dig själv? Här är några mer avancerade uppgifter som kombinerar flera koncept!

### Bonus 1: CI/CD Pipeline Image

**Mål:** Bygg en multi-stage Dockerfile för en Spring Boot-app som även kör tester.

**Instruktioner:**

1. Skapa en multi-stage Dockerfile med tre stages:
   - **Stage 1**: Kör Maven-tester
   - **Stage 2**: Bygg JAR-filen (endast om tester passerar)
   - **Stage 3**: Runtime-imagen med bara JRE
2. Implementera så att bygget failar om tester inte passerar
3. Optimera för maximal caching av dependencies

<details>
  <summary>Hints</summary>
  <ul>
    <li>Första stage: <code>RUN ./mvnw test</code></li>
    <li>Andra stage: <code>RUN ./mvnw package -DskipTests</code> (redan testade)</li>
    <li>Tredje stage: kopiera JAR från build stage</li>
    <li>Cacha dependencies: kopiera pom.xml först, kör <code>./mvnw dependency:go-offline</code></li>
    <li>Om tester failar stoppar Docker build automatiskt</li>
  </ul>
</details>

**Exempel struktur:**

```dockerfile
# ========================================
# Stage 1: TEST
# ========================================
FROM eclipse-temurin:17-jdk-alpine AS tester

WORKDIR /build

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline

COPY src ./src

# Kör tester - bygget failar här om tester inte passar
RUN ./mvnw test

# ========================================
# Stage 2: BUILD
# ========================================
FROM eclipse-temurin:17-jdk-alpine AS builder

WORKDIR /build

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline

COPY src ./src

# Skippa tester här - redan körda i test stage
RUN ./mvnw package -DskipTests

# ========================================
# Stage 3: RUNTIME
# ========================================
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Kopiera JAR från builder stage
COPY --from=builder /build/target/app.jar .

# Skapa non-root användare
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

EXPOSE 8080

# Optimera JVM för container
ENV JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"

CMD ["sh", "-c", "java ${JAVA_OPTS} -jar app.jar"]
```

```bash
$ docker build -t spring-app:tested .

# Om tester failar:
[+] Building 45.2s (12/15)
 => [tester 5/5] RUN ./mvnw test
 => ERROR [tester 5/5] RUN ./mvnw test
------
 > [tester 5/5] RUN ./mvnw test:
Tests run: 5, Failures: 1, Errors: 0, Skipped: 0
[ERROR] BUILD FAILURE
------
failed to solve: process "/bin/sh -c ./mvnw test" did not complete successfully
```

**Utmaning:** Lägg till en fjärde stage som kör integration-tester mot en testdatabas!

---

### Bonus 2: Development vs Production Setup

**Mål:** Skapa separata Docker Compose-konfigurationer för utveckling och produktion.

**Instruktioner:**

1. Skapa tre filer:
   - `docker-compose.yml` - Bas-konfiguration
   - `docker-compose.dev.yml` - Development overrides
   - `docker-compose.prod.yml` - Production overrides
2. Development ska ha:
   - Bind mounts för hot reload
   - Exponerade portar för debugging
   - Debug logging
   - Spring DevTools aktiverat
3. Production ska ha:
   - Endast volumes (inte bind mounts)
   - Minimal exponerade portar
   - Optimerade resource limits
   - Health checks
   - Restart policies

<details>
  <summary>Hints</summary>
  <ul>
    <li>Bas-filen har gemensam konfiguration</li>
    <li>Override-filer ändrar/lägger till specifik config</li>
    <li><code>docker-compose -f docker-compose.yml -f docker-compose.dev.yml up</code></li>
    <li><code>docker-compose.override.yml</code> läses automatiskt</li>
    <li>Använd <code>target:</code> i build för att välja Dockerfile stage</li>
  </ul>
</details>

**Exempel struktur:**

```yaml
# docker-compose.yml (bas-konfiguration)
version: "3.8"

services:
  app:
    build:
      context: .
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

```yaml
# docker-compose.dev.yml
version: "3.8"

services:
  app:
    build:
      target: development
    ports:
      - "8080:8080"
      - "5005:5005" # Debug port
    volumes:
      - ./src:/app/src
      - ./pom.xml:/app/pom.xml
    environment:
      SPRING_PROFILES_ACTIVE: development
      JAVA_OPTS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
    command: ./mvnw spring-boot:run

  db:
    ports:
      - "5432:5432" # Exponera för lokal access
```

```yaml
# docker-compose.prod.yml
version: "3.8"

services:
  app:
    build:
      target: production
    environment:
      SPRING_PROFILES_ACTIVE: production
      JAVA_OPTS: "-Xmx512m -Xms256m -XX:+UseContainerSupport"
    restart: unless-stopped
    healthcheck:
      test: [
        "CMD",
        "wget",
        "--no-verbose",
        "--tries=1",
        "--spider",
        "http://localhost:8080/actuator/health",
      ]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 768M
        reservations:
          cpus: "0.5"
          memory: 512M

  db:
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 1G

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - app
    restart: unless-stopped
```

**Exempel kommando:**

```bash
# Development (använd override)
$ docker-compose up

# Eller explicit
$ docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

# Production
$ docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d --scale app=5
```

---

### Bonus 3: Monitoring Stack

**Mål:** Lägg till monitoring och observability till din stack.

**Instruktioner:**

1. Utgå från en Spring Boot+PostgreSQL setup
2. Lägg till Prometheus för metrics
3. Lägg till Grafana för visualization
4. Konfigurera Spring Boot att exponera metrics via Micrometer
5. Skapa en Grafana-dashboard som visar:
   - Request rate
   - Response time
   - Error rate
   - Database connections
   - JVM metrics (heap, GC, threads)
   - Container resources

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd <code>micrometer-registry-prometheus</code> för Spring Boot metrics</li>
    <li>Prometheus image: <code>prom/prometheus</code></li>
    <li>Grafana image: <code>grafana/grafana</code></li>
    <li>Prometheus config: <code>prometheus.yml</code> definierar targets</li>
    <li>Grafana port: 3000</li>
    <li>Konfigurera Prometheus som data source i Grafana</li>
    <li>Spring Boot Actuator exponerar metrics på <code>/actuator/prometheus</code></li>
  </ul>
</details>

**Exempel struktur:**

```xml
<!-- Lägg till Micrometer i pom.xml -->
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```properties
# application.properties
management.endpoints.web.exposure.include=health,info,prometheus
management.metrics.export.prometheus.enabled=true
```

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "spring-boot"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["app:8080"]
```

```yaml
# docker-compose.yml (lägg till dessa services)
services:
  # ... existing services ...
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - monitoring
    depends_on:
      - prometheus

networks:
  monitoring:
    driver: bridge

volumes:
  prometheus-data:
  grafana-data:
```

```bash
$ docker-compose up -d

# Öppna Grafana: http://localhost:3000 (admin/admin)
# Lägg till Prometheus data source: http://prometheus:9090
# Importera Spring Boot dashboard (ID: 4701)
# Njut av alla metrics! 📊
```

**Utmaning:** Lägg även till Loki för log aggregation och visualisera logs i Grafana!

---

## Sammanfattning

Grattis! 🎉 Om du kommit hit har du jobbat igenom:

- **Del 1**: Grundläggande Docker-kommandon, containers, volumes, networking och environment variables
- **Del 2**: Att skriva Dockerfiles, optimera builds, multi-stage builds, och säkerhet
- **Del 3**: Docker Compose för multi-container applikationer, networking, health checks, och scaling

Du har nu en solid grund i Docker och kan:

- Köra och hantera containers
- Bygga egna images effektivt med Java/Spring Boot
- Orkestrera multi-container applikationer
- Sätta upp development- och production-miljöer
- Implementera best practices för säkerhet och performance

**Nästa steg:**

- Fortsätt öva genom att dockerisera dina egna Java-projekt
- Utforska Kubernetes för större deployments
- Lär dig om CI/CD pipelines med Docker och GitHub Actions
- Djupdyk i container security och image scanning

Keep on containerizing!
