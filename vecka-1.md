# Övningar - Vecka 1

Välkommen till den första veckans övningar! Här får du träna på de tre grundpelarna för skalbara system: skalbarhet, load balancing och caching.

Övningarna är uppdelade i tre delar och går från enklare till mer utmanande. Ta dig tid att fundera över alla koncept - när det koller till skalbarhet är det viktigt att förstå principerna!

**Tips:** Jobba gärna tillsammans med en kurskamrat och diskutera lösningarna. Det finns ofta flera svar, och diskussionen är minst lika viktig som lösningen.

---

## Del 1: Skalbarhet

I det här avsnittet tränar du på att analysera och designa skalbara system. Du kommer jobba med flaskhalsar, olika skalningsstrategier, och lära dig när stateful vs stateless är lämpligt.

### Övning 1: Identifiera flaskhalsen

**Mål:** Lära dig att hitta vad som begränsar systemets kapacitet.

**Instruktioner:**

Du har byggt en blogg-app med följande arkitektur:

- Spring Boot API (kan hantera 200 requests/sekund)
- PostgreSQL databas (kan hantera 50 queries/sekund)
- Redis cache (kan hantera 10,000 operations/sekund)
- Varje request gör i snitt 2 databasanrop

Din app får plötsligt 100 nya användare per sekund som alla läser blogginlägg.

**a)** Vilken komponent blir flaskhalsen först?

**b)** Vid hur många användare/sekund kommer systemet att börja få problem?

**c)** Föreslå en lösning för att höja kapaciteten.

<details>
  <summary>Hints</summary>
  <ul>
    <li>Räkna ut kapaciteten för varje komponent baserat på användarbeteende</li>
    <li>Flaskhalsen är den komponent som når sin gräns först</li>
    <li>Tänk på hur caching kan minska databasbelastningen</li>
  </ul>
</details>

**Exempel på analys:**

```
Komponentanalys:
-----------------
Spring Boot API: 200 req/s
PostgreSQL: 50 queries/s
Redis: 10,000 ops/s

Med 2 DB-anrop per request:
- 25 requests/s = 50 queries/s (databas maxad)
- 200 requests/s = API-kapacitet

Flaskhals: PostgreSQL databasen
Max användare: 25/s innan problem
```

---

### Övning 2: Vertikal vs Horisontell skalning

**Mål:** Förstå tradeoffs mellan olika skalningsstrategier.

**Instruktioner:**

Du har en Spring Boot-app som körs på en server med 4GB RAM och 2 CPU-kärnor. Appen börjar få kapacitetsproblem vid 100 samtidiga användare. Du har två alternativ:

**Alternativ A (Vertikal):** Uppgradera till 16GB RAM och 8 CPU-kärnor (kostar 4x mer)

**Alternativ B (Horisontell):** Köp 3 extra servrar identiska med nuvarande (kostar 3x mer) + en load balancer

**a)** Vilka fördelar och nackdelar har varje alternativ?

**b)** Vilket alternativ skulle du välja och varför?

**c)** Finns det situationer där det ena alternativet är uppenbart bättre än det andra?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Tänk på redundans - vad händer om servern kraschar?</li>
    <li>Överväg framtida skalning - hur lätt är det att växa mer?</li>
    <li>Finns det ett maxtak för vertikal skalning?</li>
    <li>Kräver din app omskrivning för något av alternativen?</li>
  </ul>
</details>

**Exempel struktur:**

```
Alternativ A (Vertikal):
+ Fördelar:
  - Enkel implementation (ingen kod-ändring)
  - Ingen komplex arkitektur
  - [Fyll i fler...]

- Nackdelar:
  - Single point of failure
  - [Fyll i fler...]

Alternativ B (Horisontell):
+ Fördelar:
  - Redundans (failover möjligt)
  - [Fyll i fler...]

- Nackdelar:
  - Kräver load balancer
  - [Fyll i fler...]

Min rekommendation: [Ditt val och motivering]
```

---

### Övning 3: Beräkna instansbehov

**Mål:** Kunna dimensionera system baserat på last och kapacitet.

**Instruktioner:**

Din webshop har följande förutsättningar:

- En instans av appen kan hantera 50 samtidiga användare
- Under Black Friday förväntar du 2000 samtidiga användare
- Du vill ha 20% overhead (buffert) för säkerhets skull
- Om en instans går ner ska systemet fortfarande klara belastningen

**a)** Hur många instanser behöver du minst under Black Friday?

**b)** Hur många instanser bör du faktiskt köra med tanke på overhead och redundans?

**c)** Din databas klarar 500 queries/sekund. Om varje användare gör 5 requests/minut och varje request gör 2 databasanrop, hur många användare kan databasen hantera?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Börja med grundbehovet: användare / kapacitet per instans</li>
    <li>Lägg till overhead (multiplicera med 1.20 för 20%)</li>
    <li>För redundans: N+1 (om N instanser behövs, kör N+1)</li>
    <li>Konvertera requests/minut till requests/sekund för databasberäkningen</li>
  </ul>
</details>

**Exempel struktur:**

```
Beräkning:

1. Grundbehov:
   2000 användare / 50 per instans = 40 instanser

2. Med 20% overhead:
   40 × 1.20 = 48 instanser

3. Med N+1 redundans:
   48 + 1 = 49 instanser

4. Databas-kapacitet:
   [Din beräkning här...]
```

---

### Övning 4: Stateful vs Stateless - Problemet

**Mål:** Förstå varför stateful tjänster är problematiska för skalning.

**Instruktioner:**

Du har en `ShoppingCartService` som ser ut såhär:

```java
@Service
public class ShoppingCartService {
    private Map<String, List<Item>> carts = new HashMap<>();
    
    public void addItem(String userId, Item item) {
        carts.computeIfAbsent(userId, k -> new ArrayList<>()).add(item);
    }
    
    public List<Item> getCart(String userId) {
        return carts.getOrDefault(userId, new ArrayList<>());
    }
}
```

Du kör 3 instanser av appen med en load balancer som använder round-robin.

**a)** Rita ett diagram som visar vad som händer när:

1. Användaren lägger till vara (request går till Instans 1)
2. Användaren tittar på varukorgen (request går till Instans 2)
3. Användaren går till kassan (request går till Instans 3)

**b)** Förklara varför användaren ser en tom varukorg i steg 2 och 3.

**c)** Vilka problem kan detta orsaka för användaren och företaget?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Varje instans har sin egen HashMap i minnet</li>
    <li>Instanserna delar inte minne med varandra</li>
    <li>Round-robin betyder att requests fördelas jämnt mellan instanser</li>
    <li>Tänk på användarupplevelsen och potentiell förlust av data</li>
  </ul>
</details>

**Exempel struktur:**

```
Diagram:

Request 1: Add vara → [Load Balancer] → [Instans 1]
                                         HashMap: {user123: [vara1]}

Request 2: Get cart → [Load Balancer] → [Instans 2]
                                         HashMap: {} (tom!)

Request 3: Checkout → [Load Balancer] → [Instans 3]
                                         HashMap: {} (tom!)

Problem:
1. [Ditt svar...]
2. [Ditt svar...]
```

---

### Övning 5: Stateless-lösning med Redis

**Mål:** Lära sig göra en stateful service stateless med extern state-lagring.

**Instruktioner:**

Skriv om `ShoppingCartService` från föregående övning så att den blir stateless genom att använda Redis.

**a)** Skriv pseudokod eller Java-kod för den nya implementationen.

**b)** Förklara varför det nu spelar ingen roll vilken instans som hanterar requesten.

**c)** Vad händer om en instans kraschar mitt i en användar-session?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd RedisTemplate eller Spring Data Redis</li>
    <li>Spara varje användares cart i Redis med userId som key</li>
    <li>Tänk på TTL - hur länge ska varukorgen finnas kvar?</li>
    <li>Redis är delad mellan alla instanser</li>
  </ul>
</details>

**Exempel struktur:**

```java
@Service
public class ShoppingCartService {
    
    @Autowired
    private RedisTemplate<String, List<Item>> redis;
    
    public void addItem(String userId, Item item) {
        // Din implementation här
        String key = "cart:" + userId;
        // ...
    }
    
    public List<Item> getCart(String userId) {
        // Din implementation här
    }
}
```

---

### Övning 6: Analysera en riktig tjänst

**Mål:** Applicera dina kunskaper på verkliga system.

**Instruktioner:**

Välj en av dessa välkända tjänster:

- **Spotify** - musikstreaming
- **Instagram** - bilddelning
- **Gmail** - e-post
- **Google Maps** - kartor och navigation

**a)** Analysera vilka delar av tjänsten som troligen är stateless och vilka som är stateful.

**b)** Identifiera minst 3 potentiella flaskhalsar i systemet.

**c)** Föreslå hur tjänsten hanterar skalning (vertikal, horisontell, eller båda).

**d)** Hur tror du de hanterar state för inloggade användare?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Stateless: operations som inte behöver komma ihåg mellan requests</li>
    <li>Stateful: användar-sessions, uploads i progress, live-data</li>
    <li>Flaskhalsar: databas, fillagring, nätverk, CPU för processing</li>
    <li>Tänk på geografisk distribution och CDN</li>
  </ul>
</details>

**Exempel struktur:**

```
Tjänst: Spotify

Stateless komponenter:
- Sökning av låtar (samma sökning ger samma resultat)
- [Fyll i fler...]

Stateful komponenter:
- Playback position (var i låten är användaren?)
- [Fyll i fler...]

Flaskhalsar:
1. Streaming av musik till miljontals samtidiga användare
   Lösning: [Din analys...]
2. [Fyll i fler...]

Skalning:
[Din analys av hur de troligen skalar...]

Session-hantering:
[Din analys av hur de hanterar inloggade användare...]
```

---

### Övning 7: Design en skalbar arkitektur

**Mål:** Rita och resonera kring en komplett skalbar systemarkitektur.

**Instruktioner:**

Du ska bygga en skalbar nyhetsapp där användare kan:

- Läsa artiklar (mycket läsning)
- Kommentera artiklar (lite skrivning)
- Få personliga rekommendationer (dyra beräkningar)

**a)** Rita ett arkitekturdiagram som visar:

- Flera applikationsinstanser
- Databas(er)
- Cache-lager
- Load balancer
- Externa tjänster om nödvändigt

**b)** Markera i diagrammet var flaskhalsar troligen uppstår.

**c)** Förklara hur varje komponent skalar när användare ökar från 1000 till 100,000.

**d)** Vilka delar ska vara stateless och varför?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Artiklar läses ofta men ändras sällan → perfekt för caching</li>
    <li>Rekommendationer är dyra → cacha dem per användare</li>
    <li>Kommentarer skrivs till databas men kan cachas för läsning</li>
    <li>Överväg read replicas för databasen</li>
  </ul>
</details>

**Exempel struktur:**

```
                      [Users]
                         |
                   [Load Balancer]
                         |
        +----------------+----------------+
        |                |                |
    [App 1]          [App 2]          [App 3]
        |                |                |
        +---------[Redis Cache]-----------+
                         |
                    [Database]
                    
Flaskhalsar:
- [Markera i diagrammet och förklara]

Skalning 1K → 100K användare:
- App: [Din strategi...]
- Redis: [Din strategi...]
- Database: [Din strategi...]
```

---

### Övning 8: Auto-scaling strategi

**Mål:** Förstå när och hur man ska automatiskt skala.

**Instruktioner:**

Din app har följande beteende under en vecka:

- **Vardag 08-18:** 500 samtidiga användare
- **Vardag 18-23:** 200 samtidiga användare
- **Vardag 23-08:** 50 samtidiga användare
- **Helg:** 100 samtidiga användare hela dagen

En instans klarar 100 användare. Du betalar per instans per timme.

**a)** Designa en auto-scaling policy:

- När ska nya instanser startas?
- När ska instanser stängas ner?
- Hur många min/max instanser?

**b)** Beräkna hur många instanser som behövs för varje tidsperiod.

**c)** Varför ska du inte stänga ner instanser omedelbart när lasten minskar?

**d)** Vad händer om det tar 2 minuter att starta en ny instans men lasten ökar plötsligt på 30 sekunder?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Lägg till buffer - kör aldrig på 100% kapacitet</li>
    <li>Scale up snabbt, scale down långsamt</li>
    <li>Ha alltid minst 2 instanser för redundans</li>
    <li>Överväg "cooldown periods" för att undvika flapping</li>
  </ul>
</details>

**Exempel struktur:**

```
Auto-scaling policy:

Triggers:
- Scale up: CPU > 70% i 2 minuter
- Scale down: CPU < 30% i 10 minuter

Min instanser: 2 (alltid, för redundans)
Max instanser: 10

Instansbehov per period:
08-18 vardag: 500 användare / 100 = 5 instanser + buffer = 6 instanser
[Fortsätt för andra perioder...]

Problem vid snabb last-ökning:
[Din analys...]
```

---

## Del 2: Load Balancing

Nu tränar du på att förstå och använda load balancing för att fördela trafik mellan instanser. Du kommer lära dig olika algoritmer, rita arkitekturer, och hantera failure-scenarios.

### Övning 1: Round-robin simulering

**Mål:** Förstå hur round-robin-algoritmen fungerar i praktiken.

**Instruktioner:**

Du har 3 instanser (A, B, C) och en load balancer med round-robin. 10 requests kommer in i ordning.

**a)** Rita eller beskriv vilken instans som får vilken request.

**b)** Om instans B plötsligt kraschar efter request 5, hur fördelas request 6-10?

**c)** Är fördelningen rättvis om request 1, 4, 7 tar 5 sekunder medan övriga tar 0.5 sekunder?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Round-robin går i tur och ordning: A → B → C → A → B → C...</li>
    <li>När en instans är nere hoppar load balancern över den</li>
    <li>Round-robin bryr sig inte om hur lång tid requests tar</li>
  </ul>
</details>

**Exempel struktur:**

```
Round-robin fördelning:
Request 1 → Instans A
Request 2 → Instans B
Request 3 → Instans C
Request 4 → [Fortsätt...]

Efter B kraschar (request 6-10):
Request 6 → [Din lösning...]

Tidanalys:
[Beräkna total tid per instans och analysera rättvisa]
```

---

### Övning 2: Välja rätt algoritm

**Mål:** Lära sig när olika load balancing-algoritmer passar bäst.

**Instruktioner:**

För varje scenario nedan, välj den mest lämpliga load balancing-algoritmen (round-robin, least connections, IP hash, weighted round-robin) och motivera varför:

**Scenario 1:** Ett API där 90% av requests tar 10ms men 10% tar 5 sekunder (rapportgenerering).

**Scenario 2:** En chat-app där användar-sessions måste behålla WebSocket-connection till samma server.

**Scenario 3:** Tre servrar där en är ny och kraftfull (16 cores) och två är äldre (4 cores).

**Scenario 4:** Ett stateless REST API där alla requests tar ungefär lika lång tid.

<details>
  <summary>Hints</summary>
  <ul>
    <li>Least connections = bra när requests tar olika lång tid</li>
    <li>IP hash = bra för sticky sessions</li>
    <li>Weighted = bra när servrar har olika kapacitet</li>
    <li>Round-robin = enklast när allt är lika</li>
  </ul>
</details>

**Exempel struktur:**

```
Scenario 1: [Rapporter och snabba requests]
Algoritm: Least connections
Motivering: 
- Servrar som jobbar med långsamma rapporter får färre nya requests
- Snabba requests fördelas till lediga servrar
- Förhindrar att en server blir överbelastad med långsamma jobb

Scenario 2: [Din analys...]
```

---

### Övning 3: Rita load balancer-arkitektur

**Mål:** Visualisera hur load balancing fungerar i en komplett arkitektur.

**Instruktioner:**

Rita ett detaljerat arkitekturdiagram för en webshop som visar:

**a)** En load balancer som tar emot HTTPS-trafik på port 443

**b)** 4 backend-instanser av Spring Boot-appen (port 8080)

**c)** En PostgreSQL databas som alla instanser delar

**d)** Ett Redis-cache som alla instanser delar

**e)** Markera i diagrammet:

- Vilka portar som används var
- Kommunikationsriktningar (pilar)
- Vilka komponenter som kan skala horisontellt

<details>
  <summary>Hints</summary>
  <ul>
    <li>Load balancer är ofta den enda komponenten exponerad till internet</li>
    <li>Backend-instanser är typiskt i ett privat nätverk</li>
    <li>Databas och cache delas mellan alla instanser</li>
    <li>Använd pilar för att visa request-flow</li>
  </ul>
</details>

**Exempel struktur:**

```
                    [Internet]
                        |
                   [DNS: shop.se]
                        |
                    :443 (HTTPS)
                        |
              [Nginx Load Balancer]
                        |
      +-----------------+-----------------+
      |                 |                 |
   :8080             :8080             :8080
      |                 |                 |
  [App 1]           [App 2]           [App 3]
      |                 |                 |
      +-------+---------+---------+-------+
              |                   |
         [PostgreSQL]         [Redis]
          :5432               :6379

Skalbara komponenter: [Markera vilka och förklara]
```

---

### Övning 4: Nginx-konfiguration

**Mål:** Skriva en grundläggande nginx load balancer-konfiguration.

**Instruktioner:**

Skriv en `nginx.conf` som:

**a)** Definierar en upstream-grupp med 3 backend-servrar:

- localhost:8080
- localhost:8081
- localhost:8082

**b)** Använder least connections-algoritm

**c)** Sätter health checks: max 2 failures, 20 sekunders timeout

**d)** Lyssnar på port 80 och skickar all trafik till backend

**e)** Sätter rätt headers så backend känner till användarens IP

<details>
  <summary>Hints</summary>
  <ul>
    <li>upstream-block definierar backend-servrar</li>
    <li>least_conn; aktiverar least connections</li>
    <li>max_fails och fail_timeout konfigurerar health checks</li>
    <li>proxy_set_header sätter headers</li>
    <li>Titta på exempel i 02-load-balancing.md</li>
  </ul>
</details>

**Exempel struktur:**

```nginx
upstream backend {
    least_conn;
    
    server localhost:8080 max_fails=2 fail_timeout=20s;
    # Fortsätt här...
}

server {
    listen 80;
    
    location / {
        proxy_pass http://backend;
        # Lägg till headers här...
    }
}
```

---

### Övning 5: Failure scenario-analys

**Mål:** Förstå vad som händer när komponenter går ner.

**Instruktioner:**

Du har ett system med:

- 1 load balancer
- 4 app-instanser (varje klarar 100 req/s)
- 1 databas
- Totalt får du 300 req/s

Analysera vad som händer i följande scenarios:

**a)** En app-instans kraschar. Hur påverkas systemet?

**b)** Två app-instanser kraschar samtidigt. Vad händer?

**c)** Load balancern kraschar. Kan systemet fortsätta fungera?

**d)** Databasen går ner i 30 sekunder. Hur påverkas användarna?

**e)** Designa en lösning för att hantera scenario c (load balancer-krasch).

<details>
  <summary>Hints</summary>
  <ul>
    <li>Beräkna kapacitet efter varje krasch</li>
    <li>Tänk på single points of failure</li>
    <li>Överväg redundans för kritiska komponenter</li>
    <li>Failover load balancer med floating IP</li>
  </ul>
</details>

**Exempel struktur:**

```
Scenario A: 1 instans kraschar
- Kapacitet före: 4 × 100 = 400 req/s
- Kapacitet efter: 3 × 100 = 300 req/s
- Nuvarande last: 300 req/s
- Status: Systemet klarar sig precis!
- Användarupplevelse: [Din analys...]

Scenario B: 2 instanser kraschar
[Din analys...]

Scenario C: Load balancer kraschar
[Din analys och lösningsförslag...]
```

---

### Övning 6: Health checks-implementation

**Mål:** Skapa en robust health check-endpoint.

**Instruktioner:**

Skriv en Spring Boot health check-endpoint (`/health`) som:

**a)** Returnerar HTTP 200 "OK" om allt fungerar

**b)** Returnerar HTTP 503 "UNHEALTHY" om något är fel

**c)** Kollar följande:

- Databas-connection fungerar
- Redis-connection fungerar
- Disk space > 10%
- Memory usage < 90%

**d)** Inkluderar detaljer i svaret (status för varje check)

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd Spring Boot Actuator eller skriv egen endpoint</li>
    <li>DataSource.getConnection() för DB-check</li>
    <li>RedisTemplate.hasKey() för Redis-check</li>
    <li>Runtime.getRuntime() för memory/disk</li>
  </ul>
</details>

**Exempel struktur:**

```java
@RestController
public class HealthController {
    
    @Autowired
    private DataSource dataSource;
    
    @Autowired
    private RedisTemplate<String, String> redis;
    
    @GetMapping("/health")
    public ResponseEntity<HealthStatus> health() {
        HealthStatus status = new HealthStatus();
        
        // Database check
        try {
            dataSource.getConnection().close();
            status.setDatabase("OK");
        } catch (Exception e) {
            status.setDatabase("DOWN");
            // Din kod här...
        }
        
        // Redis check
        // [Din kod här...]
        
        // Memory check
        // [Din kod här...]
        
        if (status.isHealthy()) {
            return ResponseEntity.ok(status);
        } else {
            return ResponseEntity.status(503).body(status);
        }
    }
}
```

---

### Övning 7: Sticky sessions-problemet

**Mål:** Förstå problem med sticky sessions och när de behövs.

**Instruktioner:**

Du har en äldre legacy-app som MÅSTE använda sticky sessions (den sparar state i minnet). Du kör 5 instanser.

**a)** Om en instans får 20% av trafiken och den kraschar, vad händer med användarna på den instansen?

**b)** Hur blir fördelningen av users över instanser ojämn över tid?

**c)** Varför är det svårt att göra deployment utan downtime med sticky sessions?

**d)** Föreslå en migrationsstrategi för att göra appen stateless.

<details>
  <summary>Hints</summary>
  <ul>
    <li>Sticky users "fastnar" på sin instans</li>
    <li>Olika instanser kan få olika många users</li>
    <li>Vid krasch förlorar users sin session-data</li>
    <li>Migration: Flytta state till Redis steg för steg</li>
  </ul>
</details>

**Exempel struktur:**

```
Scenario: Instans kraschar med 20% av users

Före:
Instans 1: 200 users (20%)
Instans 2: 200 users (20%)
Instans 3: 200 users (20%)  ← KRASCHAR
Instans 4: 200 users (20%)
Instans 5: 200 users (20%)

Efter:
[Din analys av vad som händer...]

Migrationsstrategi:
Steg 1: [Ditt förslag...]
Steg 2: [Ditt förslag...]
```

---

### Övning 8: Global load balancing

**Mål:** Förstå load balancing på geografisk nivå.

**Instruktioner:**

Din app används globalt. Du har datacenter i:

- Stockholm (Europa)
- New York (USA)
- Tokyo (Asien)

**a)** Rita ett diagram som visar hur en användare i Paris når rätt datacenter.

**b)** Vilken teknologi används för geografisk load balancing? (Tips: inte Nginx)

**c)** Vad händer om Stockholm-datacentret går ner?

**d)** Hur skiljer sig detta från "vanlig" load balancing inom ett datacenter?

<details>
  <summary>Hints</summary>
  <ul>
    <li>DNS-baserad geo load balancing (Route53, CloudFlare)</li>
    <li>Latency-based routing väljer närmaste datacenter</li>
    <li>Failover till annat datacenter vid problem</li>
    <li>Data synkronisering mellan datacenter är kritiskt</li>
  </ul>
</details>

**Exempel struktur:**

```
User flow (användare i Paris):

1. User → paris-user.example.com
2. DNS → [Din förklaring av vad som händer...]
3. [Fortsätt...]

Datacenter failover:
[Din analys...]

Skillnader mot lokal load balancing:
- [Skill 1...]
- [Skill 2...]
```

---

## Del 3: Caching

I det här avsnittet tränar du på att använda cache för att göra appar snabbare och mer skalbara. Du lär dig när caching är bra, hur man invaliderar cache, och hur man använder Redis.

### Övning 1: Räkna cache-vinsten

**Mål:** Förstå den konkreta performance-förbättringen från caching.

**Instruktioner:**

Din app har en metod `getProductDetails(productId)`:

- Utan cache: tar 80ms (databasen är långsam)
- Med cache: tar 2ms

Under en dag får du:

- 10,000 requests för olika produkter (cache miss alla)
- 90,000 requests för samma 100 populära produkter (kan cachas)

**a)** Beräkna total responstid för alla requests UTAN cache.

**b)** Beräkna total responstid MED cache (antag att populära produkter cachas efter första anropet).

**c)** Hur många gånger snabbare är systemet med cache?

**d)** Om databasen klarar max 50 queries/sekund, kan den hantera all trafik utan cache?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Utan cache: alla 100,000 requests tar 80ms</li>
    <li>Med cache: första anropet per produkt = miss (80ms), resten = hit (2ms)</li>
    <li>100 populära produkter = 100 misses + 89,900 hits</li>
    <li>Konvertera till queries/sekund för att jämföra mot databas-kapacitet</li>
  </ul>
</details>

**Exempel struktur:**

```
Utan cache:
- 100,000 requests × 80ms = 8,000,000ms = 8,000 sekunder

Med cache:
- Olika produkter: 10,000 × 80ms = 800,000ms
- Populära produkter misses: 100 × 80ms = 8,000ms  
- Populära produkter hits: 89,900 × 2ms = 179,800ms
- Total: [Din beräkning...]

Speedup: [Beräkning...]

Database load utan cache:
100,000 requests/dag = [konvertera till req/s...]
```

---

### Övning 2: Cache eller inte cache?

**Mål:** Lära sig identifiera vad som bör cachas.

**Instruktioner:**

För varje data-typ nedan, bestäm om den ska cachas och motivera:

1. **Produktbeskrivningar** i en webshop
2. **Aktuellt lagersaldo** för produkter
3. **Användarens kontobalans** i en bank-app
4. **Väderprognos** från extern API (uppdateras varje timme)
5. **Antal likes** på ett Instagram-inlägg
6. **Användarens profilbild-URL**
7. **Senaste 10 transaktionerna** för ett bankkonto
8. **Statisk "Om oss"-sida** på en webbplats

För varje, betygsätt: ✅ Bör cachas, ⚠️ Kan cachas med försiktighet, ❌ Bör ej cachas

<details>
  <summary>Hints</summary>
  <ul>
    <li>Tänk på hur ofta data ändras</li>
    <li>Hur kritiskt är det att data är exakt rätt?</li>
    <li>Kan gammal data orsaka problem?</li>
    <li>Hur dyrt är det att hämta data?</li>
  </ul>
</details>

**Exempel struktur:**

```
1. Produktbeskrivningar
   Bedömning: ✅ Bör cachas
   Motivering:
   - Ändras sällan (kanske några gånger per månad)
   - Läses mycket ofta
   - Okej om beskrivning är lite gammal i 1 timme
   - TTL: 1 timme

2. Lagersaldo
   Bedömning: [Din bedömning]
   Motivering: [Ditt resonemang...]
   TTL (om cache): [Förslag...]
```

---

### Övning 3: Välj rätt TTL

**Mål:** Förstå hur man sätter lämpliga TTL-värden.

**Instruktioner:**

För varje scenario, föreslå ett lämpligt TTL (Time To Live) och motivera:

**a)** Användarprofil (namn, email, profilbild) - uppdateras kanske en gång i månaden av användaren

**b)** Nyhetsfeed på startsidan - nya artiklar publiceras varje timme

**c)** Produktpris - kan ändras flera gånger om dagen, speciellt under kampanjer

**d)** System-konfiguration - ändras typ aldrig, kanske vid deployment

**e)** API-response från väder-tjänst - uppdateras var 30:e minut

**f)** Antal obesvarade meddelanden för en användare - ändras när nya meddelanden kommer

<details>
  <summary>Hints</summary>
  <ul>
    <li>Balansera mellan fräsch data och cache-nytta</li>
    <li>Använd längre TTL för data som sällan ändras</li>
    <li>Kombinera TTL med manuell invalidation för bästa resultat</li>
    <li>TTL är ett säkerhetsnät om du missar att invalidera</li>
  </ul>
</details>

**Exempel struktur:**

```
Scenario A: Användarprofil
TTL: 1 timme (3600 sekunder)
Motivering:
- Uppdateras sällan av användare
- Okej om ändringar syns inom en timme
- Kombinera med manuell invalidation vid uppdatering
- Ger stor cache hit ratio

Scenario B: Nyhetsfeed
TTL: [Ditt förslag...]
Motivering: [Ditt resonemang...]
```

---

### Övning 4: Cache invalidation-strategi

**Mål:** Designa en komplett invalidationsstrategi.

**Instruktioner:**

Du har en blogg-app med följande entiteter:

- **Posts** (blogginlägg)
- **Comments** (kommentarer på inlägg)
- **Authors** (författare)

Följande operationer finns:

- Läs ett inlägg (inkl. alla kommentarer)
- Läs alla inlägg av en författare
- Skapa nytt inlägg
- Uppdatera ett inlägg
- Ta bort ett inlägg
- Lägga till kommentar

**a)** Vilka cache-nycklar behövs? (t.ex. `post:123`, `author:5:posts`)

**b)** Skriv pseudokod för att läsa ett inlägg med cache.

**c)** Skriv pseudokod för att uppdatera ett inlägg och invalidera rätt cache.

**d)** Vad händer när en kommentar läggs till? Vilken cache måste invalideras?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Tänk på alla platser där samma data visas</li>
    <li>Ett inlägg kan finnas i flera cache-nycklar</li>
    <li>Kommentarer är del av post-vyn</li>
    <li>Använd @Cacheable, @CachePut, @CacheEvict</li>
  </ul>
</details>

**Exempel struktur:**

```java
// Cache nycklar:
// - post:{id} → enskilt inlägg med kommentarer
// - author:{id}:posts → alla inlägg av en författare
// - recent-posts → senaste 10 inläggen

@Cacheable("post")
public Post getPost(Long postId) {
    Post post = postRepository.findById(postId);
    post.setComments(commentRepository.findByPostId(postId));
    return post;
}

@Caching(
    put = @CachePut(value = "post", key = "#post.id"),
    evict = {
        @CacheEvict(value = "author:posts", key = "#post.authorId"),
        // [Vilka fler cache behöver invalideras?...]
    }
)
public Post updatePost(Post post) {
    return postRepository.save(post);
}

// [Fortsätt för andra operationer...]
```

---

### Övning 5: Redis operations

**Mål:** Lära sig grundläggande Redis-kommandon.

**Instruktioner:**

Skriv Redis-kommandon för följande scenarios:

**a)** Spara en användares session med 30 minuters TTL

**b)** Hämta sessionen

**c)** Uppdatera TTL till 60 minuter utan att ändra data

**d)** Kolla hur lång tid som är kvar på sessionen

**e)** Ta bort sessionen (logout)

**f)** Spara en lista med användarens 5 senaste sökningar

**g)** Hämta alla sökningar

**h)** Radera alla nycklar som börjar med "session:" (för test-cleanup)

<details>
  <summary>Hints</summary>
  <ul>
    <li>SETEX för SET med TTL samtidigt</li>
    <li>GET för att hämta</li>
    <li>EXPIRE för att sätta ny TTL</li>
    <li>TTL för att kolla återstående tid</li>
    <li>DEL för att radera</li>
    <li>LPUSH/RPUSH för listor</li>
    <li>LRANGE för att hämta från lista</li>
  </ul>
</details>

**Exempel struktur:**

```bash
# a) Spara session med 30 min TTL
SETEX session:abc123 1800 "user_id=42;name=Anna"

# b) Hämta session
GET session:abc123

# c) Uppdatera TTL
EXPIRE session:abc123 3600

# [Fortsätt för resten...]
```

---

### Övning 6: Spring Cache implementation

**Mål:** Implementera caching i en Spring Boot-service.

**Instruktioner:**

Du har följande service (utan cache):

```java
@Service
public class MovieService {
    
    @Autowired
    private MovieRepository movieRepository;
    
    public Movie getMovie(Long id) {
        return movieRepository.findById(id).orElseThrow();
    }
    
    public List<Movie> getMoviesByGenre(String genre) {
        return movieRepository.findByGenre(genre);
    }
    
    public Movie addMovie(Movie movie) {
        return movieRepository.save(movie);
    }
    
    public Movie updateMovie(Movie movie) {
        return movieRepository.save(movie);
    }
    
    public void deleteMovie(Long id) {
        movieRepository.deleteById(id);
    }
}
```

**a)** Lägg till cache-annotations (@Cacheable, @CachePut, @CacheEvict)

**b)** Använd cache-namnet "movies" för individuella filmer och "moviesByGenre" för genrelistor

**c)** Se till att cachen invalideras korrekt vid add/update/delete

**d)** Skriv även konfigurationen för olika TTL per cache (movies: 1h, moviesByGenre: 30min)

<details>
  <summary>Hints</summary>
  <ul>
    <li>@Cacheable på read-metoder</li>
    <li>@CachePut på update (kör metod + uppdatera cache)</li>
    <li>@CacheEvict på delete</li>
    <li>@Caching för att kombinera flera cache-operationer</li>
    <li>RedisCacheConfiguration för TTL-inställningar</li>
  </ul>
</details>

**Exempel struktur:**

```java
@Service
public class MovieService {
    
    @Cacheable(value = "movies", key = "#id")
    public Movie getMovie(Long id) {
        return movieRepository.findById(id).orElseThrow();
    }
    
    @Cacheable(value = "moviesByGenre", key = "#genre")
    public List<Movie> getMoviesByGenre(String genre) {
        return movieRepository.findByGenre(genre);
    }
    
    @Caching(evict = {
        // [Vilka caches ska invalideras vid add?...]
    })
    public Movie addMovie(Movie movie) {
        return movieRepository.save(movie);
    }
    
    // [Fortsätt för update och delete...]
}

// Configuration
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public RedisCacheManagerBuilderCustomizer cacheCustomizer() {
        return builder -> builder
            // [Din TTL-konfiguration här...]
    }
}
```

---

### Övning 7: Cache hit/miss-analys

**Mål:** Analysera och förbättra cache hit ratio.

**Instruktioner:**

Du har implementerat cache för ditt API. Efter en vecka ser statistiken ut såhär:

```
Cache: "products"
- Total requests: 100,000
- Cache hits: 60,000
- Cache misses: 40,000
- Hit ratio: 60%

Cache: "users"  
- Total requests: 50,000
- Cache hits: 45,000
- Cache misses: 5,000
- Hit ratio: 90%

Cache: "search-results"
- Total requests: 200,000
- Cache hits: 20,000  
- Cache misses: 180,000
- Hit ratio: 10%
```

**a)** Vilken cache fungerar bäst? Vilken sämst?

**b)** Vad kan låg hit ratio för "search-results" bero på?

**c)** Föreslå tre sätt att förbättra "products" hit ratio från 60% till 80%.

**d)** Är 90% hit ratio för "users" tillräckligt bra, eller kan det förbättras?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Hög hit ratio = många användare frågar efter samma data</li>
    <li>Låg hit ratio = mycket unik data eller för kort TTL</li>
    <li>Sökresultat är ofta unika per sökning</li>
    <li>Förbättra genom: längre TTL, cache warming, cacha populära items</li>
  </ul>
</details>

**Exempel struktur:**

```
Analys:

Bäst: "users" med 90% hit ratio
- Mycket bra! Nästan alla user-lookups från cache
- [Fler kommentarer...]

Sämst: "search-results" med 10% hit ratio
- Mycket dålig hit ratio
- Orsaker:
  1. Varje användare söker på olika saker
  2. [Fyll i fler orsaker...]

Förbättring av "products":
1. Cache warming: Förladdiga de 100 mest populära produkterna
   → Effekt: [Din uppskattning...]
2. [Fyll i fler förslag...]

"Users" 90%:
[Din analys om det kan förbättras...]
```

---

### Övning 8: Cache-aside pattern implementation

**Mål:** Implementera cache-aside pattern manuellt (utan annotations).

**Instruktioner:**

Implementera en `CachedProductService` som använder cache-aside pattern:

**a)** Skriv en metod `getProduct(Long id)` som:

1. Kollar först i Redis cache
2. Vid hit: returnera från cache
3. Vid miss: hämta från databas, spara i cache, returnera

**b)** Lägg till logging för att se cache hits/misses

**c)** Hantera fallet när Redis är nere (fallback till databas)

**d)** Sätt TTL på 1 timme för cachade produkter

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd RedisTemplate för att prata med Redis</li>
    <li>opsForValue().get() för att hämta</li>
    <li>opsForValue().set(key, value, timeout) för att spara med TTL</li>
    <li>Try-catch runt Redis-anrop för error handling</li>
  </ul>
</details>

**Exempel struktur:**

```java
@Service
public class CachedProductService {
    
    private static final Logger log = LoggerFactory.getLogger(CachedProductService.class);
    
    @Autowired
    private RedisTemplate<String, Product> redisTemplate;
    
    @Autowired
    private ProductRepository productRepository;
    
    public Product getProduct(Long id) {
        String cacheKey = "product:" + id;
        
        // 1. Try cache first
        try {
            Product cached = redisTemplate.opsForValue().get(cacheKey);
            if (cached != null) {
                log.info("✅ Cache HIT for product {}", id);
                return cached;
            }
        } catch (Exception e) {
            log.warn("⚠️ Redis error, falling back to database", e);
            // Fortsätt till databas
        }
        
        // 2. Cache miss - hämta från DB
        log.info("❌ Cache MISS for product {}", id);
        Product product = productRepository.findById(id)
            .orElseThrow(() -> new NotFoundException("Product not found"));
        
        // 3. Spara i cache
        try {
            redisTemplate.opsForValue().set(
                cacheKey, 
                product, 
                Duration.ofHours(1)
            );
            log.info("💾 Saved product {} to cache", id);
        } catch (Exception e) {
            log.warn("⚠️ Failed to cache product {}", id, e);
            // Inte kritiskt, returnera ändå
        }
        
        return product;
    }
    
    // [Implementera även updateProduct och deleteProduct med cache invalidation...]
}
```

---

## Bonusuppgifter (Valfritt)

Dessa övningar är mer utmanande och kombinerar flera koncept från alla tre delar. Perfekt om du vill testa dig själv!

### Bonus 1: Designa en komplett skalbar arkitektur

**Mål:** Sätta ihop allt du lärt dig i en verklig arkitektur.

**Instruktioner:**

Du ska bygga **"StreamFlix"** - en Netflix-klon för video-streaming. Systemet ska hantera:

- **1 miljon aktiva användare** samtidigt
- **100,000 videos** i katalogen
- Användare kan:
  - Bläddra och söka videos
  - Streama video
  - Lägga till favoriter
  - Se rekommendationer

**a)** Rita en komplett arkitektur som inkluderar:

- Load balancers (på flera nivåer om nödvändigt)
- App-instanser
- Databas(er) - typ, antal, replication
- Cache-lager - vad cachas och varför
- CDN för video-filer
- Message queue (om behövs)

**b)** För varje komponent, specificera:

- Antal instanser
- Skalningsstrategi (vertikal/horisontell)
- Hur den hanterar failure

**c)** Beskriv dataflödet när en användare:

1. Söker efter "action movies"
2. Klickar på en video
3. Börjar streama videon

**d)** Identifiera de 3 största flaskhalsarna och hur du löser dem.

**e)** Beräkna ungefärliga kostnader (gör rimliga antaganden):

- Antal servrar behövs
- Databas-instanser
- Redis-minne
- Bandbredd för streaming

<details>
  <summary>Hints</summary>
  <ul>
    <li>Video-streaming kräver enorm bandbredd → CDN är kritiskt</li>
    <li>Metadata (videos, users) kan cachas aggressivt</li>
    <li>Sök-funktionalitet kanske behöver Elasticsearch</li>
    <li>Rekommendationer kan precompute:as och cachas</li>
    <li>Geografisk distribution är viktigt för latency</li>
  </ul>
</details>

---

### Bonus 2: Cache stampede-problemet

**Mål:** Förstå och lösa ett avancerat cache-problem.

**Instruktioner:**

**Cache stampede** inträffar när:

1. En populär cache-key går ut (TTL löper ut)
2. Många requests kommer samtidigt
3. Alla ser cache miss
4. Alla queries databasen samtidigt
5. Databasen överbelastas

**Scenario:**

- Du har en produktsida som får 10,000 requests/sekund
- Cache TTL är 1 timme
- När TTL går ut tar det 5 sekunder att bygga cache (komplex query)

**a)** Förklara exakt vad som händer när cache går ut kl 14:00:00.

**b)** Hur många databas-queries sker under de 5 sekunderna cache regenereras?

**c)** Implementera en lösning med **cache locking**:

- Första thread som ser miss får "låsa" och bygga cache
- Andra threads väntar på att första tråden blir klar

**d)** (Avancerat) Implementera **probabilistic early expiration**:

- Regenerera cache lite INNAN den går ut
- Baserat på sannolikhet som ökar när TTL närmar sig

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd Redis SETNX för att skapa ett lock</li>
    <li>Sätt TTL på lock för att undvika deadlock</li>
    <li>Threads utan lock kan antingen vänta eller använda stale cache</li>
    <li>Probabilistic: if (random() < (expiry_time / ttl)) { regenerate() }</li>
  </ul>
</details>

**Exempel struktur:**

```java
@Service
public class CacheStampedeService {
    
    @Autowired
    private RedisTemplate<String, Product> redis;
    
    public Product getProductSafe(Long id) {
        String cacheKey = "product:" + id;
        String lockKey = "lock:" + id;
        
        // 1. Try cache
        Product cached = redis.opsForValue().get(cacheKey);
        if (cached != null) {
            return cached;
        }
        
        // 2. Cache miss - try to acquire lock
        Boolean lockAcquired = redis.opsForValue()
            .setIfAbsent(lockKey, "locked", Duration.ofSeconds(10));
        
        if (lockAcquired) {
            try {
                // Vi fick lock - bygga cache
                Product product = buildExpensiveProduct(id);
                redis.opsForValue().set(cacheKey, product, Duration.ofHours(1));
                return product;
            } finally {
                // Släpp lock
                redis.delete(lockKey);
            }
        } else {
            // Någon annan bygger cache - vänta och försök igen
            // [Din implementation...]
        }
    }
}
```

---

### Bonus 3: Multi-level caching

**Mål:** Implementera ett flernivås cache-system.

**Instruktioner:**

Implementera ett cache-system med tre nivåer:

**Level 1 (L1):** Lokalt minne i varje app-instans (snabbast, men inte delad)\
**Level 2 (L2):** Redis (delad, snabb)\
**Level 3 (L3):** Databas (långsammast)

**a)** Skriv en `MultiLevelCache` klass som:

- Kollar L1 först
- Vid L1 miss: kolla L2, spara i L1
- Vid L2 miss: kolla L3, spara i L2 och L1
- Returnera data

**b)** Implementera `put()` som uppdaterar ALLA nivåer

**c)** Implementera `invalidate()` som tömmer ALLA nivåer

**d)** Diskutera: Vad är tradeoffs med multi-level caching?

**e)** Hur hanterar du cache coherency (L1 på en instans blir inaktuell när annan instans uppdaterar)?

<details>
  <summary>Hints</summary>
  <ul>
    <li>L1 kan vara en enkel ConcurrentHashMap</li>
    <li>L2 är Redis via RedisTemplate</li>
    <li>För coherency: använd Redis pub/sub för invalidation-meddelanden</li>
    <li>Sätt kort TTL på L1 (sekunder) och längre på L2 (minuter)</li>
  </ul>
</details>

**Exempel struktur:**

```java
@Component
public class MultiLevelCache<K, V> {
    
    // L1: Lokal cache
    private final Map<K, CacheEntry<V>> localCache = new ConcurrentHashMap<>();
    
    // L2: Redis
    @Autowired
    private RedisTemplate<K, V> redis;
    
    // L3: Database (injiceras)
    private Function<K, V> databaseLoader;
    
    public V get(K key) {
        // Level 1: Local memory
        CacheEntry<V> l1Entry = localCache.get(key);
        if (l1Entry != null && !l1Entry.isExpired()) {
            log.debug("L1 HIT: {}", key);
            return l1Entry.getValue();
        }
        
        // Level 2: Redis
        try {
            V l2Value = redis.opsForValue().get(key);
            if (l2Value != null) {
                log.debug("L2 HIT: {}", key);
                // Populate L1
                localCache.put(key, new CacheEntry<>(l2Value, Duration.ofSeconds(30)));
                return l2Value;
            }
        } catch (Exception e) {
            log.warn("L2 error", e);
        }
        
        // Level 3: Database
        log.debug("L3 (database): {}", key);
        V dbValue = databaseLoader.apply(key);
        
        // Populate L2 and L1
        // [Din implementation...]
        
        return dbValue;
    }
    
    public void put(K key, V value) {
        // [Uppdatera alla nivåer...]
    }
    
    public void invalidate(K key) {
        // [Rensa alla nivåer...]
        // [Skicka pub/sub meddelande till andra instanser...]
    }
}
```

---

## Sammanfattning

Grattis! Du har nu jobbat igenom övningar som täcker:

**Skalbarhet:**

- Identifiera flaskhalsar
- Välja mellan vertikal och horisontell skalning
- Dimensionera system
- Hantera stateful vs stateless
- Auto-scaling strategier

**Load Balancing:**

- Olika algoritmer (round-robin, least connections, IP hash)
- Nginx-konfiguration
- Health checks
- Failure scenarios
- Global load balancing

**Caching:**

- Beräkna cache-vinster
- Välja vad som ska cachas
- TTL-strategier
- Cache invalidation
- Redis operations
- Spring Cache annotations
- Cache hit ratio-analys

**Nästa steg:**

1. Implementera dessa koncept i ditt projekt
2. Testa och mät skillnaden
3. Fortsätt till nästa vecka: Docker och containerisering!

Kom ihåg: Teorin är viktig, men praktiken är kritisk. Bygg, testa, mät, iterera!
