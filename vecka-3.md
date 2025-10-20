# Övningar - Vecka 3

Den här veckan djupdyker vi i microservices, message brokers, och sätter ihop allt till en komplett skalbar arkitektur! Övningarna bygger på varandra och förbereder dig för slutuppgiften.

## Del 1: Microservices

Nu är det dags att dela upp din monolitiska applikation i mindre, självständiga tjänster! Kom ihåg: börja enkelt och bygg gradvis upp komplexiteten.

### Övning 1: Identifiera Service Boundaries

**Mål:** Lära dig att identifiera lämpliga gränser mellan microservices baserat på business capabilities.

**Instruktioner:**
Du har en e-handelsapplikation med följande funktionalitet:

- Användarregistrering och inloggning
- Produktkatalog och sökning
- Kundvagn
- Beställningar
- Betalningar
- Leveransspårning
- Produktrecensioner
- Rekommendationer

Rita ett diagram som visar hur du skulle dela upp detta i microservices. För varje service, skriv ner:

1. Vilket ansvar har servicen?
2. Vilka andra services behöver den kommunicera med?
3. Vilken data äger servicen?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Tänk på business capabilities, inte tekniska lager</li>
    <li>En service = en bounded context från domänen</li>
    <li>Varje service ska kunna deployeras oberoende</li>
    <li>Undvik att services delar databas</li>
    <li>Fråga dig: "Kan denna feature skalas oberoende?"</li>
  </ul>
</details>

**Exempel struktur:**

```
User Service
├── Ansvar: Autentisering, användarprofiler
├── Kommunicerar med: Order Service (hämta användarinfo)
└── Data: users-tabellen

Product Service
├── Ansvar: Produktkatalog, sökning, kategorier
├── Kommunicerar med: Order Service (produktinfo), Review Service (betyg)
└── Data: products-tabellen, categories-tabellen

Order Service
├── Ansvar: Skapa ordrar, orderhistorik
├── Kommunicerar med: User Service, Product Service, Payment Service, Inventory Service
└── Data: orders-tabellen, order_items-tabellen
```

---

### Övning 2: Skapa Din Första Microservice

**Mål:** Bygga en fristående microservice med eget API och egen databas.

**Instruktioner:**
Skapa en `product-service` som en separat Spring Boot-applikation:

1. Skapa ett nytt Spring Boot-projekt (port 8081)
2. Implementera en Product-entitet med: id, name, description, price, stock
3. Skapa REST endpoints:
   - `GET /products` - lista alla produkter
   - `GET /products/{id}` - hämta en produkt
   - `POST /products` - skapa ny produkt
   - `PUT /products/{id}` - uppdatera produkt
4. Använd H2 eller PostgreSQL som databas
5. Lägg till några testprodukter

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd Spring Initializr med dependencies: Spring Web, Spring Data JPA, H2/PostgreSQL</li>
    <li>Sätt server.port=8081 i application.properties</li>
    <li>Använd @RestController för API:t</li>
    <li>Skapa CommandLineRunner för att lägga till testdata</li>
    <li>Testa med Postman eller curl</li>
  </ul>
</details>

**Exempel struktur:**

```java
// Product.java
@Entity
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String description;
    private Double price;
    private Integer stock;
    // getters, setters
}

// ProductController.java
@RestController
@RequestMapping("/products")
public class ProductController {
    @Autowired
    private ProductRepository productRepository;
    
    @GetMapping
    public List<Product> getAllProducts() {
        return productRepository.findAll();
    }
    
    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {
        return productRepository.findById(id)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    }
    // ... fler endpoints
}
```

---

### Övning 3: Service-to-Service Communication med RestTemplate

**Mål:** Lära dig hur microservices kommunicerar med varandra via HTTP.

**Instruktioner:**
Skapa en `order-service` (port 8082) som pratar med `product-service`:

1. Skapa nytt Spring Boot-projekt för order-service
2. Implementera en Order-entitet med: id, productId, quantity, totalPrice, status
3. När en order skapas, ska order-service:
   - Anropa product-service för att hämta produktinfo och pris
   - Beräkna totalpris (pris × quantity)
   - Spara ordern
4. Implementera endpoint: `POST /orders` som tar emot productId och quantity
5. Testa genom att skapa en order och verifiera att den hämtar produktdata

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd RestTemplate för HTTP-anrop</li>
    <li>Konfigurera RestTemplate som en @Bean</li>
    <li>URL till product-service: "http://localhost:8081/products/{id}"</li>
    <li>Hantera fallet när produkten inte finns (404)</li>
    <li>Logga vad som händer för debugging</li>
  </ul>
</details>

**Exempel struktur:**

```java
// OrderService.java
@Service
public class OrderService {
    @Autowired
    private RestTemplate restTemplate;
    
    @Autowired
    private OrderRepository orderRepository;
    
    public Order createOrder(Long productId, Integer quantity) {
        // Hämta produktinfo från product-service
        String url = "http://localhost:8081/products/" + productId;
        Product product = restTemplate.getForObject(url, Product.class);
        
        if (product == null) {
            throw new RuntimeException("Product not found");
        }
        
        // Skapa order
        Order order = new Order();
        order.setProductId(productId);
        order.setQuantity(quantity);
        order.setTotalPrice(product.getPrice() * quantity);
        order.setStatus("PENDING");
        
        return orderRepository.save(order);
    }
}

// Config.java
@Configuration
public class AppConfig {
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

---

### Övning 4: Feign Client för Enklare Kommunikation

**Mål:** Använda Feign för deklarativ och mer elegant service-to-service kommunikation.

**Instruktioner:**
Refaktorera `order-service` för att använda Feign istället för RestTemplate:

1. Lägg till Spring Cloud OpenFeign dependency
2. Aktivera Feign med `@EnableFeignClients`
3. Skapa ett ProductClient-interface med `@FeignClient`
4. Refaktorera OrderService för att använda ProductClient
5. Testa att allt fungerar som förut

<details>
  <summary>Hints</summary>
  <ul>
    <li>Dependency: spring-cloud-starter-openfeign</li>
    <li>Använd @FeignClient(name = "product-service", url = "http://localhost:8081")</li>
    <li>Definiera metoder i interface precis som REST endpoints</li>
    <li>Spring skapar implementationen automatiskt</li>
    <li>Mycket renare kod än RestTemplate!</li>
  </ul>
</details>

**Exempel struktur:**

```java
// ProductClient.java
@FeignClient(name = "product-service", url = "http://localhost:8081")
public interface ProductClient {
    @GetMapping("/products/{id}")
    Product getProduct(@PathVariable Long id);
    
    @GetMapping("/products")
    List<Product> getAllProducts();
}

// OrderService.java (refaktorerad)
@Service
public class OrderService {
    @Autowired
    private ProductClient productClient;  // Mycket enklare!
    
    @Autowired
    private OrderRepository orderRepository;
    
    public Order createOrder(Long productId, Integer quantity) {
        Product product = productClient.getProduct(productId);
        
        Order order = new Order();
        order.setProductId(productId);
        order.setQuantity(quantity);
        order.setTotalPrice(product.getPrice() * quantity);
        order.setStatus("PENDING");
        
        return orderRepository.save(order);
    }
}
```

---

### Övning 5: Error Handling mellan Services

**Mål:** Lära dig hantera fel när microservices kommunicerar och en service är nere.

**Instruktioner:**
Lägg till robust felhantering i order-service:

1. Implementera en ErrorDecoder för Feign som hanterar olika HTTP-statuskoder
2. Lägg till try-catch i OrderService
3. Hantera specifika fel:
   - 404: Produkten finns inte
   - 503: Product-service är nere
   - Timeout: Product-service svarar inte
4. Returnera användbara felmeddelanden till klienten
5. Testa genom att stänga av product-service och försöka skapa en order

<details>
  <summary>Hints</summary>
  <ul>
    <li>Feign kastar FeignException för fel</li>
    <li>Använd @ControllerAdvice för global exception handling</li>
    <li>Lägg till timeouts i Feign-konfiguration</li>
    <li>Returnera ResponseEntity med lämplig statuskod</li>
    <li>Logga alla fel för debugging</li>
  </ul>
</details>

**Exempel struktur:**

```java
// GlobalExceptionHandler.java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(FeignException.NotFound.class)
    public ResponseEntity<ErrorResponse> handleProductNotFound(FeignException.NotFound ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse("Produkten finns inte"));
    }
    
    @ExceptionHandler(FeignException.ServiceUnavailable.class)
    public ResponseEntity<ErrorResponse> handleServiceUnavailable(FeignException.ServiceUnavailable ex) {
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE)
            .body(new ErrorResponse("Product-service är tillfälligt nere, försök igen senare"));
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGenericError(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(new ErrorResponse("Ett oväntat fel inträffade"));
    }
}

// application.yml
feign:
  client:
    config:
      default:
        connectTimeout: 5000
        readTimeout: 5000
```

---

### Övning 6: Data Duplication och Eventual Consistency

**Mål:** Förstå varför data dupliceras i microservices och hantera eventual consistency.

**Instruktioner:**
Modifiera Order-entiteten för att spara produktdata lokalt:

1. Lägg till fält i Order: productName, productPrice (duplicerade från Product)
2. När en order skapas, spara både productId OCH productName/productPrice
3. Nu kan order-service visa orders utan att anropa product-service!
4. Implementera `GET /orders/{id}` som returnerar order med produktinfo
5. Diskutera: Vad händer om produktpriset ändras i product-service?

<details>
  <summary>Hints</summary>
  <ul>
    <li>Data duplication är OK i microservices!</li>
    <li>Spara ett "snapshot" av produktdata vid ordertillfället</li>
    <li>Detta är historisk data - priset när ordern lades</li>
    <li>För aktuell produktinfo, anropa product-service</li>
    <li>Trade-off: duplicerad data vs färre API-anrop</li>
  </ul>
</details>

**Exempel struktur:**

```java
// Order.java (uppdaterad)
@Entity
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private Long productId;
    private String productName;      // Duplicerad!
    private Double productPrice;     // Duplicerad!
    private Integer quantity;
    private Double totalPrice;
    private String status;
    private LocalDateTime createdAt;
    
    // getters, setters
}

// OrderService.java
public Order createOrder(Long productId, Integer quantity) {
    Product product = productClient.getProduct(productId);
    
    Order order = new Order();
    order.setProductId(productId);
    order.setProductName(product.getName());        // Spara snapshot
    order.setProductPrice(product.getPrice());      // Spara snapshot
    order.setQuantity(quantity);
    order.setTotalPrice(product.getPrice() * quantity);
    order.setStatus("PENDING");
    order.setCreatedAt(LocalDateTime.now());
    
    return orderRepository.save(order);
}
```

---

### Övning 7: Circuit Breaker Pattern

**Mål:** Implementera circuit breaker för att förhindra cascading failures.

**Instruktioner:**
Lägg till Resilience4j circuit breaker i order-service:

1. Lägg till Resilience4j dependency
2. Annotera produktanrop med `@CircuitBreaker`
3. Implementera en fallback-metod som returnerar defaultvärden
4. Konfigurera circuit breaker settings (failure threshold, wait time)
5. Testa: Stäng av product-service, gör flera requests, se hur circuit öppnas

<details>
  <summary>Hints</summary>
  <ul>
    <li>Dependency: spring-cloud-starter-circuitbreaker-resilience4j</li>
    <li>@CircuitBreaker(name = "productService", fallbackMethod = "fallbackMethod")</li>
    <li>Fallback-metoden måste ha samma signatur + Exception-parameter</li>
    <li>Konfigurera i application.yml under resilience4j.circuitbreaker</li>
    <li>Circuit öppnas efter X misslyckade anrop</li>
  </ul>
</details>

**Exempel struktur:**

```java
// OrderService.java
@Service
public class OrderService {
    @Autowired
    private ProductClient productClient;
    
    @CircuitBreaker(name = "productService", fallbackMethod = "createOrderFallback")
    public Order createOrder(Long productId, Integer quantity) {
        Product product = productClient.getProduct(productId);
        // ... skapa order
    }
    
    // Fallback om product-service är nere
    public Order createOrderFallback(Long productId, Integer quantity, Exception ex) {
        log.warn("Product service nere, använder fallback för product: {}", productId);
        
        Order order = new Order();
        order.setProductId(productId);
        order.setProductName("Produkt (tillfälligt otillgänglig)");
        order.setProductPrice(0.0);
        order.setQuantity(quantity);
        order.setStatus("PENDING_VERIFICATION");
        
        return orderRepository.save(order);
    }
}

// application.yml
resilience4j:
  circuitbreaker:
    instances:
      productService:
        registerHealthIndicator: true
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

---

### Övning 8: API Versioning

**Mål:** Lära dig versioner API:er så att gamla klienter fortsätter fungera vid ändringar.

**Instruktioner:**
Implementera API-versioning i product-service:

1. Skapa en ny version av Product-modellen (ProductV2) med ett nytt fält: category
2. Implementera endpoints för både v1 och v2:
   - `GET /api/v1/products/{id}` - returnerar ProductV1
   - `GET /api/v2/products/{id}` - returnerar ProductV2 (inkl. category)
3. Uppdatera order-service att använda v2
4. Skapa en annan klient som fortfarande använder v1
5. Verifiera att båda versionerna fungerar samtidigt

<details>
  <summary>Hints</summary>
  <ul>
    <li>Skapa separata DTO-klasser för v1 och v2</li>
    <li>Använd olika @RequestMapping för versioner</li>
    <li>Dela samma business logic, men olika responses</li>
    <li>Dokumentera när gamla versioner fasas ut</li>
    <li>Alternativ: header-baserad versioning</li>
  </ul>
</details>

**Exempel struktur:**

```java
// ProductControllerV1.java
@RestController
@RequestMapping("/api/v1/products")
public class ProductControllerV1 {
    @Autowired
    private ProductService productService;
    
    @GetMapping("/{id}")
    public ProductV1DTO getProduct(@PathVariable Long id) {
        Product product = productService.getProduct(id);
        return new ProductV1DTO(product.getId(), product.getName(), 
                                product.getPrice());
    }
}

// ProductControllerV2.java
@RestController
@RequestMapping("/api/v2/products")
public class ProductControllerV2 {
    @Autowired
    private ProductService productService;
    
    @GetMapping("/{id}")
    public ProductV2DTO getProduct(@PathVariable Long id) {
        Product product = productService.getProduct(id);
        return new ProductV2DTO(product.getId(), product.getName(), 
                                product.getPrice(), product.getCategory());
    }
}

// Uppdatera Feign client
@FeignClient(name = "product-service", url = "http://localhost:8081")
public interface ProductClient {
    @GetMapping("/api/v2/products/{id}")
    ProductV2DTO getProduct(@PathVariable Long id);
}
```

---

## Del 2: Message Brokers

Nu lägger vi till asynkron kommunikation med RabbitMQ! Detta gör systemet mer robust och skalbart.

### Övning 1: Sätt upp RabbitMQ

**Mål:** Få RabbitMQ igång och bekanta dig med Management UI.

**Instruktioner:**

1. Starta RabbitMQ med Docker:
   ```bash
   docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
   ```
2. Öppna Management UI i webbläsaren: `http://localhost:15672`
3. Logga in med guest/guest
4. Utforska UI:n - se Queues, Exchanges, Connections
5. Skapa en test-queue manuellt via UI:n
6. Publicera ett testmeddelande till queuen via UI:n
7. Se hur meddelandet hamnar i queuen

<details>
  <summary>Hints</summary>
  <ul>
    <li>Port 5672 är för AMQP-protokollet (där appar pratar)</li>
    <li>Port 15672 är för Management UI</li>
    <li>Queues-tab visar alla köer</li>
    <li>Under Queues kan du publicera och hämta meddelanden manuellt</li>
    <li>Kolla "Get Messages" för att se vad som ligger i kön</li>
  </ul>
</details>

**Exempel output:**

```
Management UI visar:
- Overview: RabbitMQ status
- Connections: 0 (inga appar anslutna än)
- Channels: 0
- Exchanges: Default exchanges (amq.*)
- Queues: Din test-queue med 1 meddelande

När du får messages:
{
  "message": "Hello from RabbitMQ!"
}
```

---

### Övning 2: Producer - Skicka Meddelanden från Spring Boot

**Mål:** Integrera Spring Boot med RabbitMQ och skicka ditt första meddelande.

**Instruktioner:**
Skapa en enkel Spring Boot-app som producerar meddelanden:

1. Skapa nytt Spring Boot-projekt med AMQP dependency
2. Konfigurera RabbitMQ connection i application.properties
3. Skapa en @Configuration-klass som definierar en Queue
4. Skapa en MessageProducer-service som använder RabbitTemplate
5. Skapa en REST-endpoint som skickar meddelanden till queuen
6. Testa genom att anropa endpoint och se meddelandet i RabbitMQ UI

<details>
  <summary>Hints</summary>
  <ul>
    <li>Dependency: spring-boot-starter-amqp</li>
    <li>spring.rabbitmq.host=localhost i application.properties</li>
    <li>RabbitTemplate injekteras automatiskt av Spring Boot</li>
    <li>Använd convertAndSend() för att skicka meddelanden</li>
    <li>Kolla Management UI för att se meddelandet</li>
  </ul>
</details>

**Exempel struktur:**

```java
// RabbitConfig.java
@Configuration
public class RabbitConfig {
    @Bean
    public Queue myQueue() {
        return new Queue("test-queue", true);
    }
}

// MessageProducer.java
@Service
public class MessageProducer {
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    public void sendMessage(String message) {
        rabbitTemplate.convertAndSend("test-queue", message);
        System.out.println("Meddelande skickat: " + message);
    }
}

// MessageController.java
@RestController
@RequestMapping("/api/messages")
public class MessageController {
    @Autowired
    private MessageProducer producer;
    
    @PostMapping
    public ResponseEntity<String> sendMessage(@RequestBody String message) {
        producer.sendMessage(message);
        return ResponseEntity.ok("Meddelande skickat!");
    }
}

// application.properties
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=guest
spring.rabbitmq.password=guest
```

---

### Övning 3: Consumer - Ta Emot och Processa Meddelanden

**Mål:** Skapa en consumer som lyssnar på queuen och processar meddelanden.

**Instruktioner:**
Skapa en separat Spring Boot-app som konsumerar meddelanden:

1. Skapa nytt projekt med AMQP dependency
2. Konfigurera samma RabbitMQ connection
3. Skapa en MessageConsumer-komponent med @RabbitListener
4. Implementera logik som processar meddelandet (t.ex. loggar och simulerar arbete)
5. Starta consumer-appen
6. Skicka meddelanden från producer-appen
7. Se hur consumer tar emot och processar dem

<details>
  <summary>Hints</summary>
  <ul>
    <li>@RabbitListener(queues = "test-queue") på metod</li>
    <li>Metoden anropas automatiskt när meddelande kommer</li>
    <li>Spring konverterar JSON till objekt automatiskt</li>
    <li>Använd Thread.sleep() för att simulera långsam processing</li>
    <li>Meddelandet försvinner från queue när det processats</li>
  </ul>
</details>

**Exempel struktur:**

```java
// MessageConsumer.java
@Component
public class MessageConsumer {
    
    @RabbitListener(queues = "test-queue")
    public void receiveMessage(String message) {
        System.out.println("Mottaget meddelande: " + message);
        
        // Simulera processing
        try {
            Thread.sleep(2000);
            System.out.println("Meddelande processat: " + message);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

---

### Övning 4: Asynkron Order Processing

**Mål:** Använd message queue för att processa ordrar asynkront.

**Instruktioner:**
Modifiera ditt e-handelssystem för asynkron orderprocessing:

1. I order-service: När en order skapas, skicka ett meddelande till "order-queue"
2. Skapa en OrderProcessor-consumer som lyssnar på "order-queue"
3. OrderProcessor ska:
   - Logga att den processar ordern
   - Simulera betalning (Thread.sleep 3 sekunder)
   - Uppdatera orderstatus till "CONFIRMED"
4. Testa: Skapa en order via API, få snabb response, se hur den processas i bakgrunden

<details>
  <summary>Hints</summary>
  <ul>
    <li>Skapa en OrderMessage-klass (POJO) för meddelandet</li>
    <li>Spring konverterar automatiskt till/från JSON</li>
    <li>User får svar direkt - processing sker asynkront</li>
    <li>Kolla logs för att se consumer-aktivitet</li>
    <li>Detta är en klassisk användning av message queues!</li>
  </ul>
</details>

**Exempel struktur:**

```java
// OrderMessage.java
public class OrderMessage {
    private Long orderId;
    private Long productId;
    private Integer quantity;
    private Double totalPrice;
    // konstruktor, getters, setters
}

// OrderService.java (i order-service)
@Service
public class OrderService {
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    public Order createOrder(Long productId, Integer quantity) {
        // Skapa order i databas
        Order order = new Order();
        order.setStatus("PENDING");
        order = orderRepository.save(order);
        
        // Skicka för asynkron processing
        OrderMessage message = new OrderMessage(
            order.getId(), productId, quantity, order.getTotalPrice()
        );
        rabbitTemplate.convertAndSend("order-queue", message);
        
        System.out.println("Order skapad, skickas för processing");
        return order;  // Returnerar direkt!
    }
}

// OrderProcessor.java (separat app eller samma)
@Component
public class OrderProcessor {
    @Autowired
    private OrderRepository orderRepository;
    
    @RabbitListener(queues = "order-queue")
    public void processOrder(OrderMessage message) {
        System.out.println("Processar order: " + message.getOrderId());
        
        // Simulera betalning
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        
        // Uppdatera order
        Order order = orderRepository.findById(message.getOrderId()).get();
        order.setStatus("CONFIRMED");
        orderRepository.save(order);
        
        System.out.println("Order bekräftad: " + message.getOrderId());
    }
}
```

---

### Övning 5: Pub/Sub med Topics

**Mål:** Implementera publish/subscribe-pattern där flera services lyssnar på samma event.

**Instruktioner:**
Implementera ett event-driven system för "OrderPlaced":

1. Konfigurera en TopicExchange i RabbitMQ
2. Skapa tre köer: email-queue, analytics-queue, inventory-queue
3. Binda alla tre till samma exchange med routing key "order.placed"
4. När en order läggs, publicera ett OrderPlacedEvent
5. Skapa tre consumers (kan vara i samma app):
   - EmailConsumer: loggar "Skickar email..."
   - AnalyticsConsumer: loggar "Loggar i analytics..."
   - InventoryConsumer: loggar "Uppdaterar lager..."
6. Testa att alla tre får meddelandet samtidigt

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd TopicExchange istället för DirectExchange</li>
    <li>Skapa Binding mellan varje queue och exchange</li>
    <li>Alla tre consumers får samma meddelande (kopierat)</li>
    <li>Detta är klassisk pub/sub!</li>
    <li>Perfekt för events som många bryr sig om</li>
  </ul>
</details>

**Exempel struktur:**

```java
// RabbitConfig.java
@Configuration
public class RabbitConfig {
    @Bean
    public TopicExchange orderExchange() {
        return new TopicExchange("order-events");
    }
    
    @Bean
    public Queue emailQueue() {
        return new Queue("email-queue");
    }
    
    @Bean
    public Queue analyticsQueue() {
        return new Queue("analytics-queue");
    }
    
    @Bean
    public Queue inventoryQueue() {
        return new Queue("inventory-queue");
    }
    
    @Bean
    public Binding emailBinding() {
        return BindingBuilder.bind(emailQueue())
            .to(orderExchange())
            .with("order.placed");
    }
    
    @Bean
    public Binding analyticsBinding() {
        return BindingBuilder.bind(analyticsQueue())
            .to(orderExchange())
            .with("order.placed");
    }
    
    @Bean
    public Binding inventoryBinding() {
        return BindingBuilder.bind(inventoryQueue())
            .to(orderExchange())
            .with("order.placed");
    }
}

// Tre consumers
@Component
public class EmailConsumer {
    @RabbitListener(queues = "email-queue")
    public void handleOrderPlaced(OrderPlacedEvent event) {
        System.out.println("📧 Skickar bekräftelseemail för order: " + event.getOrderId());
    }
}

@Component
public class AnalyticsConsumer {
    @RabbitListener(queues = "analytics-queue")
    public void handleOrderPlaced(OrderPlacedEvent event) {
        System.out.println("📊 Loggar order i analytics: " + event.getOrderId());
    }
}

@Component
public class InventoryConsumer {
    @RabbitListener(queues = "inventory-queue")
    public void handleOrderPlaced(OrderPlacedEvent event) {
        System.out.println("📦 Uppdaterar lagersaldo för order: " + event.getOrderId());
    }
}
```

---

### Övning 6: Dead Letter Queue (DLQ)

**Mål:** Hantera meddelanden som misslyckas med dead letter queue.

**Instruktioner:**
Implementera error handling med DLQ:

1. Konfigurera order-queue med en dead-letter-exchange
2. Skapa en dead-letter-queue där misslyckade meddelanden hamnar
3. Modifiera OrderProcessor så att den kastar exception för vissa ordrar (t.ex. om quantity > 100)
4. När exception kastas, ska meddelandet gå till DLQ
5. Skapa en DLQConsumer som loggar misslyckade meddelanden
6. Testa genom att skicka en "dålig" order och se att den hamnar i DLQ

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd x-dead-letter-exchange argument på queue</li>
    <li>Kasta AmqpRejectAndDontRequeueException för att skicka till DLQ</li>
    <li>DLQ-meddelanden innehåller headers om varför de failade</li>
    <li>I produktion: inspektera DLQ och fixa problem manuellt</li>
    <li>Alternativt: retry-logik med delay</li>
  </ul>
</details>

**Exempel struktur:**

```java
// RabbitConfig.java
@Configuration
public class RabbitConfig {
    @Bean
    public Queue orderQueue() {
        Map<String, Object> args = new HashMap<>();
        args.put("x-dead-letter-exchange", "dlx");
        args.put("x-dead-letter-routing-key", "failed.orders");
        return new Queue("order-queue", true, false, false, args);
    }
    
    @Bean
    public DirectExchange deadLetterExchange() {
        return new DirectExchange("dlx");
    }
    
    @Bean
    public Queue deadLetterQueue() {
        return new Queue("failed-orders-queue", true);
    }
    
    @Bean
    public Binding dlqBinding() {
        return BindingBuilder.bind(deadLetterQueue())
            .to(deadLetterExchange())
            .with("failed.orders");
    }
}

// OrderProcessor.java
@Component
public class OrderProcessor {
    @RabbitListener(queues = "order-queue")
    public void processOrder(OrderMessage message) {
        System.out.println("Processar order: " + message.getOrderId());
        
        // Validering
        if (message.getQuantity() > 100) {
            System.err.println("Ogiltig quantity, skickar till DLQ");
            throw new AmqpRejectAndDontRequeueException(
                "Quantity får inte vara över 100"
            );
        }
        
        // Normal processing...
    }
}

// DLQConsumer.java
@Component
public class DLQConsumer {
    @RabbitListener(queues = "failed-orders-queue")
    public void handleFailedOrder(OrderMessage message) {
        System.err.println("⚠️ Misslyckad order i DLQ: " + message.getOrderId());
        // I produktion: logga till monitoring-system
        // Skicka alert till team
        // Möjliggör manuell återprocessning
    }
}
```

---

### Övning 7: Skalning med Flera Consumers

**Mål:** Se hur message queues gör det enkelt att skala horisontellt.

**Instruktioner:**
Testa load balancing mellan flera consumers:

1. Modifiera OrderProcessor så att den loggar vilket instance som processar
2. Konfigurera processing-tid till 5 sekunder (simulera långsam operation)
3. Starta OrderProcessor på tre olika portar (tre instanser)
4. Skicka 30 ordrar snabbt efter varandra
5. Se hur de fördelas mellan de tre instanserna
6. Mät total tid jämfört med en enda instans

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd server.port=8083, 8084, 8085 för olika instanser</li>
    <li>Logga en unik identifier för varje instans</li>
    <li>RabbitMQ fördelar automatiskt (round-robin)</li>
    <li>Med 3 instanser går det 3x snabbare!</li>
    <li>Detta är horisontell skalning i praktiken</li>
  </ul>
</details>

**Exempel output:**

```bash
# Instans 1 (port 8083)
Instans 1 processar order: 1
Instans 1 processar order: 4
Instans 1 processar order: 7

# Instans 2 (port 8084)
Instans 2 processar order: 2
Instans 2 processar order: 5
Instans 2 processar order: 8

# Instans 3 (port 8085)
Instans 3 processar order: 3
Instans 3 processar order: 6
Instans 3 processar order: 9

Total tid med 1 instans: 150 sekunder (30 orders × 5 sek)
Total tid med 3 instanser: 50 sekunder (parallellt!)
```

---

### Övning 8: Message Priority

**Mål:** Implementera prioritering så att viktiga meddelanden processas först.

**Instruktioner:**
Lägg till prioritet på ordrar:

1. Konfigurera order-queue med x-max-priority=10
2. Modifiera OrderMessage för att inkludera priority-fält
3. När orders skickas, sätt olika prioriteter:
   - Express orders: priority 10
   - Normal orders: priority 5
   - Bulk orders: priority 1
4. Skicka en mix av ordrar
5. Se att high-priority orders processas först även om de skickas senare

<details>
  <summary>Hints</summary>
  <ul>
    <li>Sätt x-max-priority argument på queue</li>
    <li>Använd message.getMessageProperties().setPriority()</li>
    <li>Priority är 0-255, men använd 0-10 för tydlighet</li>
    <li>Consumer ser ingen skillnad, queue hanterar ordning</li>
    <li>Använd sparsamt - overhead för RabbitMQ</li>
  </ul>
</details>

**Exempel struktur:**

```java
// RabbitConfig.java
@Bean
public Queue priorityOrderQueue() {
    Map<String, Object> args = new HashMap<>();
    args.put("x-max-priority", 10);
    return new Queue("priority-order-queue", true, false, false, args);
}

// OrderService.java
public void createExpressOrder(OrderRequest request) {
    Order order = createOrder(request);
    
    OrderMessage message = new OrderMessage(order);
    rabbitTemplate.convertAndSend("priority-order-queue", message, msg -> {
        msg.getMessageProperties().setPriority(10);  // Högsta prioritet
        return msg;
    });
}

public void createNormalOrder(OrderRequest request) {
    Order order = createOrder(request);
    
    OrderMessage message = new OrderMessage(order);
    rabbitTemplate.convertAndSend("priority-order-queue", message, msg -> {
        msg.getMessageProperties().setPriority(5);  // Normal prioritet
        return msg;
    });
}

// Test
// Skicka: Normal(5), Normal(5), Express(10), Normal(5)
// Processas: Express(10) först, sedan de tre Normal(5)
```

---

## Del 3: Sätta ihop allt

Nu kombinerar vi allt du lärt dig: microservices, message queues, load balancing, caching, och databaser!

### Övning 1: Docker Compose för Hela Systemet

**Mål:** Sätt upp hela arkitekturen med Docker Compose.

**Instruktioner:**
Skapa en docker-compose.yml som startar:

1. PostgreSQL (databas)
2. Redis (cache)
3. RabbitMQ (message broker)
4. product-service
5. order-service
6. Verifiera att alla services startar och kan prata med varandra

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd depends_on för att säkerställa rätt start-ordning</li>
    <li>Använd networks så services kan hitta varandra via namn</li>
    <li>Sätt environment variables för connection strings</li>
    <li>Exponera bara de portar som behövs externt</li>
    <li>Använd volumes för att persista data</li>
  </ul>
</details>

**Exempel struktur:**

```yaml
version: "3.8"

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - app-network

  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"
      - "15672:15672"
    networks:
      - app-network

  product-service:
    build: ./product-service
    ports:
      - "8081:8081"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/ecommerce
      SPRING_DATASOURCE_USERNAME: admin
      SPRING_DATASOURCE_PASSWORD: secret
      SPRING_REDIS_HOST: redis
      SPRING_RABBITMQ_HOST: rabbitmq
    depends_on:
      - postgres
      - redis
      - rabbitmq
    networks:
      - app-network

  order-service:
    build: ./order-service
    ports:
      - "8082:8082"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/ecommerce
      SPRING_REDIS_HOST: redis
      SPRING_RABBITMQ_HOST: rabbitmq
      PRODUCT_SERVICE_URL: http://product-service:8081
    depends_on:
      - postgres
      - redis
      - rabbitmq
      - product-service
    networks:
      - app-network

volumes:
  postgres_data:

networks:
  app-network:
    driver: bridge
```

---

### Övning 2: Nginx Load Balancer för Product Service

**Mål:** Lägg till nginx som load balancer framför flera product-service instanser.

**Instruktioner:**

1. Modifiera docker-compose.yml för att köra 3 instanser av product-service
2. Lägg till nginx-service
3. Konfigurera nginx att load balanca mellan de 3 instanserna
4. Ta bort externa portar från product-service instanser (bara nginx ska nås)
5. Testa att requests fördelas mellan instanserna

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd scale: 3 eller definiera tre separata services</li>
    <li>Nginx upstream-block listar alla instanser</li>
    <li>Använd service-namn i nginx.conf (product-service-1, etc.)</li>
    <li>Lägg till custom logging i product-service för att se vilken instans som svarar</li>
    <li>Test med curl eller Postman flera gånger</li>
  </ul>
</details>

**Exempel struktur:**

```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - product-service-1
      - product-service-2
      - product-service-3
    networks:
      - app-network

  product-service-1:
    build: ./product-service
    environment:
      SERVER_PORT: 8080
      INSTANCE_ID: "Instance-1"
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/ecommerce
      SPRING_REDIS_HOST: redis
    depends_on:
      - postgres
      - redis
    networks:
      - app-network

  product-service-2:
    build: ./product-service
    environment:
      SERVER_PORT: 8080
      INSTANCE_ID: "Instance-2"
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/ecommerce
      SPRING_REDIS_HOST: redis
    depends_on:
      - postgres
      - redis
    networks:
      - app-network

  product-service-3:
    build: ./product-service
    environment:
      SERVER_PORT: 8080
      INSTANCE_ID: "Instance-3"
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/ecommerce
      SPRING_REDIS_HOST: redis
    depends_on:
      - postgres
      - redis
    networks:
      - app-network
```

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    upstream product-backend {
        server product-service-1:8080;
        server product-service-2:8080;
        server product-service-3:8080;
    }

    server {
        listen 80;

        location /products/ {
            proxy_pass http://product-backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

---

### Övning 3: Redis Caching för Produkter

**Mål:** Implementera caching för att minska databas-load.

**Instruktioner:**

1. Lägg till Redis caching i product-service
2. Cacha produkter när de hämtas (GET /products/{id})
3. Sätt TTL till 5 minuter
4. Invalidera cache när produkt uppdateras eller tas bort
5. Testa:
   - Första anropet: tar data från databas (logga "DB hit")
   - Andra anropet: tar från cache (logga "Cache hit")
   - Efter 5 min: cache expired, DB hit igen

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd Spring Cache annotations (@Cacheable, @CacheEvict)</li>
    <li>Konfigurera RedisCacheManager med TTL</li>
    <li>Sätt cache name i @Cacheable("products")</li>
    <li>Logga för att se cache hits/misses</li>
    <li>Använd Redis CLI för att inspektera keys: docker exec -it redis redis-cli</li>
  </ul>
</details>

**Exempel struktur:**

```java
// RedisConfig.java
@Configuration
@EnableCaching
public class RedisConfig {
    
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(5))
            .disableCachingNullValues();
        
        return RedisCacheManager.builder(connectionFactory)
            .cacheDefaults(config)
            .build();
    }
}

// ProductService.java
@Service
public class ProductService {
    @Autowired
    private ProductRepository productRepository;
    
    @Cacheable(value = "products", key = "#id")
    public Product getProduct(Long id) {
        System.out.println("🔍 DB HIT - Hämtar från databas: " + id);
        return productRepository.findById(id)
            .orElseThrow(() -> new ProductNotFoundException(id));
    }
    
    @CacheEvict(value = "products", key = "#id")
    public Product updateProduct(Long id, Product product) {
        System.out.println("♻️ CACHE EVICTED för produkt: " + id);
        product.setId(id);
        return productRepository.save(product);
    }
    
    @CacheEvict(value = "products", key = "#id")
    public void deleteProduct(Long id) {
        System.out.println("♻️ CACHE EVICTED för produkt: " + id);
        productRepository.deleteById(id);
    }
}
```

---

### Övning 4: Health Checks och Monitoring

**Mål:** Lägg till health checks så nginx kan upptäcka när instanser är nere.

**Instruktioner:**

1. Aktivera Spring Boot Actuator i alla services
2. Exponera health endpoint
3. Konfigurera nginx att använda health checks (om Nginx Plus) eller passive checks
4. Testa: Stäng av en product-service instans
5. Verifiera att nginx slutar skicka trafik till den instansen
6. Starta instansen igen och se att den får trafik igen

<details>
  <summary>Hints</summary>
  <ul>
    <li>Dependency: spring-boot-starter-actuator</li>
    <li>Exponera /actuator/health i application.properties</li>
    <li>Nginx open-source har passive health checks (baserat på failed requests)</li>
    <li>Konfigurera max_fails och fail_timeout i nginx upstream</li>
    <li>Använd docker-compose stop product-service-2 för att testa</li>
  </ul>
</details>

**Exempel struktur:**

```yaml
# application.yml (i alla services)
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

```nginx
# nginx.conf (uppdaterad)
upstream product-backend {
    server product-service-1:8080 max_fails=3 fail_timeout=30s;
    server product-service-2:8080 max_fails=3 fail_timeout=30s;
    server product-service-3:8080 max_fails=3 fail_timeout=30s;
}

server {
    listen 80;

    location /products/ {
        proxy_pass http://product-backend;
        proxy_next_upstream error timeout http_500 http_502 http_503;
        proxy_connect_timeout 5s;
        proxy_send_timeout 10s;
        proxy_read_timeout 10s;
    }
    
    location /health {
        proxy_pass http://product-backend/actuator/health;
        access_log off;
    }
}
```

---

### Övning 5: Komplett E-commerce Flow

**Mål:** Sätt ihop alla komponenter i ett komplett use case.

**Instruktioner:**
Implementera hela flödet när en användare lägger en order:

1. User skapar order via order-service API
2. Order-service validerar produkt genom product-service (via nginx)
3. Product-info cachas i Redis
4. Order sparas i PostgreSQL
5. OrderPlacedEvent skickas till RabbitMQ
6. Tre consumers reagerar:
   - EmailService: loggar "Email sent"
   - InventoryService: minskar lagersaldo
   - AnalyticsService: loggar event
7. Testa hela flödet och verifiera att allt fungerar

<details>
  <summary>Hints</summary>
  <ul>
    <li>Order-service anropar nginx (http://nginx/products/{id})</li>
    <li>Nginx load-balancar till en product-service instans</li>
    <li>Product cachas i Redis för nästa anrop</li>
    <li>Alla consumers kör parallellt</li>
    <li>Kolla logs från alla services för att följa flödet</li>
  </ul>
</details>

**Exempel flow:**

```
1. POST http://localhost:8082/orders
   Body: {"productId": 1, "quantity": 2}

2. Order-Service → Nginx → Product-Service-2 (cache miss)
   → PostgreSQL → Redis (cache set) → Returnerar product

3. Order-Service sparar order i PostgreSQL
   Status: PENDING

4. Order-Service → RabbitMQ (OrderPlacedEvent)

5. RabbitMQ → broadcasts till 3 queues:
   - email-queue → EmailService: "📧 Email sent to user"
   - inventory-queue → InventoryService: "📦 Stock decreased for product 1"
   - analytics-queue → AnalyticsService: "📊 Order logged in analytics"

6. Response till användare: {"orderId": 42, "status": "PENDING"}

7. Background: Order processas och status → CONFIRMED
```

---

### Övning 6: Auto-scaling Consumers Baserat på Queue Depth

**Mål:** Förstå hur man skalar consumers dynamiskt baserat på belastning.

**Instruktioner:**

1. Skicka 100 ordrar snabbt (simulera hög load)
2. Observera queue depth i RabbitMQ Management UI
3. Manuellt skala upp order-processor till 5 instanser
4. Se hur queue töms snabbare
5. Implementera enkelt script som checkar queue depth och startar fler instanser vid behov

<details>
  <summary>Hints</summary>
  <ul>
    <li>RabbitMQ API kan ge queue depth: http://localhost:15672/api/queues</li>
    <li>Docker Compose kan skala: docker-compose up --scale order-processor=5</li>
    <li>I produktion: Kubernetes HPA (Horizontal Pod Autoscaler)</li>
    <li>Alternativ: KEDA (Kubernetes Event-Driven Autoscaling)</li>
    <li>Auto-scaling baserat på metrics är nyckeln till elasticitet</li>
  </ul>
</details>

**Exempel script:**

```bash
#!/bin/bash
# simple-autoscaler.sh

while true; do
    # Hämta queue depth från RabbitMQ API
    QUEUE_DEPTH=$(curl -s -u guest:guest http://localhost:15672/api/queues/%2F/order-queue | jq '.messages')
    
    echo "Queue depth: $QUEUE_DEPTH"
    
    if [ "$QUEUE_DEPTH" -gt 50 ]; then
        echo "High load! Scaling up to 5 instances..."
        docker-compose up -d --scale order-processor=5
    elif [ "$QUEUE_DEPTH" -lt 10 ]; then
        echo "Low load, scaling down to 2 instances..."
        docker-compose up -d --scale order-processor=2
    fi
    
    sleep 30
done
```

---

### Övning 7: Distributed Tracing

**Mål:** Implementera distributed tracing för att följa requests genom hela systemet.

**Instruktioner:**

1. Lägg till Sleuth och Zipkin i alla services
2. Starta Zipkin med Docker
3. Konfigurera alla services att skicka traces till Zipkin
4. Skapa en order och se hela trace:n i Zipkin UI
5. Analysera vilka steg som tar längst tid

<details>
  <summary>Hints</summary>
  <ul>
    <li>Dependencies: spring-cloud-starter-sleuth, spring-cloud-sleuth-zipkin</li>
    <li>Zipkin: docker run -d -p 9411:9411 openzipkin/zipkin</li>
    <li>Konfigurera spring.zipkin.base-url=http://localhost:9411</li>
    <li>Sleuth lägger automatiskt till trace ID i logs</li>
    <li>Zipkin UI: http://localhost:9411</li>
  </ul>
</details>

**Exempel output i Zipkin:**

```
Trace för Order Creation:
├─ order-service (POST /orders) - 550ms
│  ├─ nginx (proxy) - 5ms
│  ├─ product-service (GET /products/1) - 120ms
│  │  └─ PostgreSQL query - 80ms
│  │  └─ Redis cache set - 10ms
│  ├─ order-service (save order) - 50ms
│  └─ RabbitMQ publish - 15ms
└─ Async processing:
   ├─ email-service - 200ms
   ├─ inventory-service - 150ms
   └─ analytics-service - 100ms

Total: 550ms (sync) + 200ms (async)
```

---

### Övning 8: Komplett Production-Ready Setup

**Mål:** Sätt upp en production-ready arkitektur med alla best practices.

**Instruktioner:**
Skapa en komplett setup med:

1. Nginx med SSL-termination (self-signed cert för test)
2. Alla services med health checks
3. Redis med persistence
4. PostgreSQL med proper backup
5. RabbitMQ med management plugin och auth
6. Centralized logging (alla logs till samma plats)
7. Metrics-export (Prometheus format)
8. Dokumentera hela arkitekturen i en README

<details>
  <summary>Hints</summary>
  <ul>
    <li>Generera self-signed cert: openssl req -x509 -nodes -days 365 -newkey rsa:2048</li>
    <li>Redis persistence: volumes och AOF/RDB config</li>
    <li>PostgreSQL backup: pg_dump i scheduled container</li>
    <li>Centralized logging: ELK stack eller Loki</li>
    <li>Prometheus: scrape /actuator/prometheus från alla services</li>
    <li>Rita arkitekturdiagram med alla komponenter</li>
  </ul>
</details>

**Exempel docker-compose.yml snippet:**

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./nginx-ssl.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - product-service-1
      - product-service-2
      - product-service-3
      - order-service

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./backups:/backups
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5

  rabbitmq:
    image: rabbitmq:3-management
    environment:
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_USER}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD}
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD}
    volumes:
      - grafana_data:/var/lib/grafana

volumes:
  postgres_data:
  redis_data:
  rabbitmq_data:
  prometheus_data:
  grafana_data:
```

---

## Bonusuppgifter (Valfritt)

För dig som vill utmana dig själv och gå djupare!

### Bonusuppgift 1: Saga Pattern för Distributed Transactions

**Mål:** Implementera Saga pattern för att hantera distribuerade transaktioner mellan microservices.

**Instruktioner:**
Implementera en Choreography-based Saga för order-processen:

1. Order-service skapar order och publicerar OrderCreatedEvent
2. Payment-service lyssnar, processar betalning, publicerar PaymentProcessedEvent (eller PaymentFailedEvent)
3. Inventory-service lyssnar på PaymentProcessed, minskar lager, publicerar InventoryUpdatedEvent
4. Shipping-service lyssnar på InventoryUpdated, skapar shipping, publicerar ShippingCreatedEvent
5. Order-service lyssnar på alla events och uppdaterar order-status
6. **Kompensering:** Om något failar (t.ex. betalning), publicera compensating events:
   - PaymentFailedEvent → Order-service cancellar order
   - InventoryUpdateFailedEvent → Payment-service refundar
7. Implementera timeout-hantering (om ett steg tar för lång tid)
8. Testa happy path och olika failure scenarios

<details>
  <summary>Hints</summary>
  <ul>
    <li>Varje service har både event listeners och event publishers</li>
    <li>Använd correlation ID för att koppla samman alla events för samma order</li>
    <li>State machine i Order-service för att tracka saga-progress</li>
    <li>Spara saga-state i databas för recovery</li>
    <li>Implementera idempotency - samma event kan komma flera gånger</li>
    <li>Använd Dead Letter Queue för misslyckade compensations</li>
    <li>Överväg Saga Execution Coordinator (SEC) pattern för komplex logik</li>
  </ul>
</details>

**Exempel event flow:**

```
Happy Path:
OrderCreated → PaymentProcessed → InventoryUpdated → ShippingCreated → OrderCompleted

Failure Scenario (Payment Failed):
OrderCreated → PaymentFailed → OrderCancelled

Failure Scenario (Inventory Failed):
OrderCreated → PaymentProcessed → InventoryFailed → PaymentRefunded → OrderCancelled

Failure Scenario (Timeout):
OrderCreated → (30 sec timeout) → TimeoutEvent → PaymentCancelled → OrderCancelled
```

---

### Bonusuppgift 2: API Gateway med Authentication

**Mål:** Implementera en API Gateway med JWT-baserad autentisering och authorization.

**Instruktioner:**
Bygg en API Gateway som:

1. Tar emot alla externa requests (alla klienter pratar bara med gateway)
2. Implementerar JWT-autentisering:
   - POST /auth/login - returnerar JWT token
   - POST /auth/register - skapar användare
3. Validerar JWT för alla requests till backend-services
4. Routar requests till rätt microservice baserat på path
5. Lägger till user ID från JWT i header när den skickar vidare till backend
6. Implementerar rate limiting (max 100 requests/minut per användare)
7. Loggar alla requests för audit trail
8. Implementerar circuit breaker för alla backend-anrop

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd Spring Cloud Gateway</li>
    <li>JWT library: jjwt för att generera och validera tokens</li>
    <li>Implementera filter för att intercepta alla requests</li>
    <li>Använd Redis för rate limiting counter</li>
    <li>Route-konfiguration i application.yml</li>
    <li>För varje route: auth filter → rate limit filter → circuit breaker → proxy</li>
    <li>Backend-services behöver inte autentisering - gatewayen gör det</li>
  </ul>
</details>

**Exempel struktur:**

```java
// JwtAuthenticationFilter.java
@Component
public class JwtAuthenticationFilter implements GatewayFilter {
    @Autowired
    private JwtUtil jwtUtil;
    
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String authHeader = exchange.getRequest().getHeaders().getFirst("Authorization");
        
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
        
        String token = authHeader.substring(7);
        if (!jwtUtil.validateToken(token)) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }
        
        String userId = jwtUtil.extractUserId(token);
        ServerHttpRequest modifiedRequest = exchange.getRequest().mutate()
            .header("X-User-Id", userId)
            .build();
        
        return chain.filter(exchange.mutate().request(modifiedRequest).build());
    }
}

// application.yml
spring:
  cloud:
    gateway:
      routes:
        - id: product-service
          uri: lb://PRODUCT-SERVICE
          predicates:
            - Path=/api/products/**
          filters:
            - name: JwtAuthentication
            - name: RateLimit
            - name: CircuitBreaker
              args:
                name: productCB
                fallbackUri: forward:/fallback/products
        
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/api/orders/**
          filters:
            - name: JwtAuthentication
            - name: RateLimit
            - name: CircuitBreaker
              args:
                name: orderCB
                fallbackUri: forward:/fallback/orders
```

---

### Bonusuppgift 3: Multi-Tenant System med Service Mesh

**Mål:** Bygg ett multi-tenant system där flera kunder delar samma infrastruktur men har isolerad data.

**Instruktioner:**
Implementera multi-tenancy:

1. Lägg till tenant ID i alla requests (från JWT eller header)
2. Modifiera alla services för att filtrera data baserat på tenant:
   - Produkter, ordrar, användare är tenant-specifika
   - Varje tenant har sin egen data i samma databas (row-level isolation)
3. Implementera tenant-specifik caching (olika cache keys per tenant)
4. Lägg till tenant-specifika konfigurationer (t.ex. olika features)
5. Implementera cross-tenant analytics (admin kan se aggregerad data)
6. **Extra:** Deploy Istio eller Linkerd som service mesh för:
   - Automatisk mutual TLS mellan services
   - Advanced traffic routing
   - Observability utan kod-ändringar
7. Visualisera service-to-service kommunikation i Kiali

<details>
  <summary>Hints</summary>
  <ul>
    <li>Använd @FilterDef och @Filter i Hibernate för automatisk tenant-filtrering</li>
    <li>Interceptor/Filter som sätter tenant context från JWT</li>
    <li>ThreadLocal för att hålla current tenant genom hela request</li>
    <li>Cache keys: "tenant:{tenantId}:product:{productId}"</li>
    <li>Database: tenant_id kolumn i alla tabeller + composite indexes</li>
    <li>Istio: istioctl install för Kubernetes-setup</li>
    <li>Service mesh ger observability, security, och routing without changing app code</li>
  </ul>
</details>

**Exempel kod:**

```java
// TenantContext.java
public class TenantContext {
    private static ThreadLocal<String> currentTenant = new ThreadLocal<>();
    
    public static void setTenantId(String tenantId) {
        currentTenant.set(tenantId);
    }
    
    public static String getTenantId() {
        return currentTenant.get();
    }
    
    public static void clear() {
        currentTenant.remove();
    }
}

// TenantInterceptor.java
@Component
public class TenantInterceptor implements HandlerInterceptor {
    @Autowired
    private JwtUtil jwtUtil;
    
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, 
                            Object handler) {
        String token = request.getHeader("Authorization");
        String tenantId = jwtUtil.extractTenantId(token);
        TenantContext.setTenantId(tenantId);
        return true;
    }
    
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                               Object handler, Exception ex) {
        TenantContext.clear();
    }
}

// Product.java (with tenant filtering)
@Entity
@FilterDef(name = "tenantFilter", parameters = @ParamDef(name = "tenantId", type = "string"))
@Filter(name = "tenantFilter", condition = "tenant_id = :tenantId")
public class Product {
    @Id
    private Long id;
    
    @Column(name = "tenant_id")
    private String tenantId;
    
    private String name;
    private Double price;
    // ...
}

// ProductRepository.java
public interface ProductRepository extends JpaRepository<Product, Long> {
    @Query("SELECT p FROM Product p WHERE p.tenantId = :tenantId")
    List<Product> findAllByTenant(@Param("tenantId") String tenantId);
}

// ProductService.java
@Service
public class ProductService {
    @Autowired
    private EntityManager entityManager;
    
    @PostConstruct
    public void setup() {
        Session session = entityManager.unwrap(Session.class);
        Filter filter = session.enableFilter("tenantFilter");
        filter.setParameter("tenantId", TenantContext.getTenantId());
    }
}
```

---

## Sammanfattning

Grattis! Du har nu gått igenom omfattande övningar som täcker:

**Del 1 - Microservices:**

- Service boundaries och design
- Service-to-service kommunikation (RestTemplate & Feign)
- Error handling och resilience
- Data duplication och eventual consistency
- Circuit breaker pattern
- API versioning

**Del 2 - Message Brokers:**

- RabbitMQ setup och management
- Producer/consumer pattern
- Asynkron order processing
- Pub/sub med topics
- Dead letter queues
- Load balancing med flera consumers
- Message priority

**Del 3 - Integration:**

- Docker Compose för hela systemet
- Nginx load balancing
- Redis caching
- Health checks och monitoring
- Komplett e-commerce flow
- Auto-scaling consumers
- Distributed tracing
- Production-ready setup

**Bonusuppgifter:**

- Saga pattern för distributed transactions
- API Gateway med authentication
- Multi-tenant system med service mesh

Du är nu redo att bygga skalbara, distribuerade system i produktion! 🚀

**Nästa steg:**

- Kubernetes för container orchestration
- CI/CD pipelines för automatisk deployment
- Slutuppgiften där du kombinerar allt!

Lycka till! 💪
