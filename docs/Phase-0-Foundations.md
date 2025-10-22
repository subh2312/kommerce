# Phase 0: Foundations - Step-by-Step Implementation Guide

**Duration**: 2 Weeks (Weeks 0-2)  
**Goal**: Build the foundational platform with multi-tenancy, authentication, basic catalog, and caching infrastructure  
**Success Criteria**: One-command local stack, JWT auth with tenantId, basic product catalog, sub-50ms search suggestions

---

## 🎯 **Phase 0 Overview**

### **What We're Building:**

1. **API Gateway Service** - Single entry point with routing and rate limiting
2. **IAM Service** - Authentication, authorization, and user management
3. **Tenant Management Service** - Multi-tenancy configuration and isolation
4. **Event Bus Service** - Kafka integration for service communication
5. **Configuration Service** - Feature flags and tenant configuration
6. **Caching Infrastructure** - Redis for performance and search suggestions
7. **Basic Product Catalog** - Minimal product management
8. **Search Service** - Fast search suggestions with caching
9. **OIDC JWKS Service** - Centralized key management for inter-service auth
10. **Service-to-Service Auth** - Secure communication between microservices

### **Why These Services First:**

- **Foundation**: Everything else builds on these services
- **Multi-tenancy**: Core requirement for all three verticals
- **Performance**: Caching is critical for search performance
- **Security**: Authentication/authorization is essential
- **Scalability**: Event-driven architecture from the start

### **JWT-Based Tenant Isolation Strategy:**

- **Security**: tenantId embedded in signed JWT token (tamper-proof)
- **Consistency**: Single source of truth for tenant context
- **Simplicity**: Services extract tenantId from JWT, not headers
- **Performance**: Token validation happens once at API Gateway
- **Audit**: All tenant context is logged in the token

---

## 🔐 **JWT-Based Authentication Flow**

### **How Tenant Isolation Works:**

1. **User Login**: IAM service generates JWT with tenantId
2. **API Gateway**: Extracts tenantId from JWT token
3. **Header Injection**: Gateway adds tenantId to request headers
4. **Service Processing**: Services use tenantId from headers
5. **Database Queries**: All queries filtered by tenantId

### **JWT Token Structure:**

```json
{
  "sub": "user@example.com",
  "tenantId": "tenant-123",
  "userId": "user-456",
  "roles": ["CUSTOMER"],
  "iat": 1640995200,
  "exp": 1641081600
}
```

### **Security Benefits:**

- ✅ **Tamper-proof**: JWT is signed, can't be modified
- ✅ **Expiration**: Tokens expire automatically
- ✅ **Audit Trail**: All claims are logged
- ✅ **Single Source**: tenantId comes from one place
- ✅ **Performance**: Token validation happens once

---

## 🔒 **Inter-Service Authentication with OIDC JWKS**

### **Why Inter-Service Auth is Critical:**

- **Zero Trust**: Services don't trust each other without verification
- **Security**: Prevents unauthorized service-to-service calls
- **Compliance**: Required for enterprise security standards
- **Audit**: All service calls are authenticated and logged

### **OIDC JWKS Architecture:**

1. **IAM Service**: Acts as OIDC provider with JWKS endpoint
2. **Service Discovery**: `.well-known/openid_configuration` endpoint
3. **Key Management**: Centralized JWKS for all services
4. **Token Validation**: Services validate tokens using JWKS
5. **Key Rotation**: Automatic key rotation without downtime

### **Service-to-Service Flow:**

1. **Service A** calls **Service B** with JWT token
2. **Service B** validates JWT using JWKS from IAM
3. **Service B** extracts tenantId and user context
4. **Service B** processes request with proper context
5. **Audit**: All calls are logged with service identity

---

## 📋 **Week 1: Core Infrastructure & IAM**

### **Day 1-2: Project Setup & Monorepo Structure**

#### **Step 1.1: Initialize Monorepo with Nx**

```bash
# Create project directory
mkdir ecommerce-platform
cd ecommerce-platform

# Initialize Nx workspace
npx create-nx-workspace@latest . --preset=empty --packageManager=npm

# Add Java/Spring Boot support
npm install @nx/java
nx g @nx/java:init
```

#### **Step 1.2: Create Service Structure**

```bash
# Create services directory
mkdir -p services
mkdir -p shared
mkdir -p infrastructure
mkdir -p docs

# Generate Spring Boot services
nx g @nx/java:application api-gateway --directory=services/api-gateway
nx g @nx/java:application iam-service --directory=services/iam-service
nx g @nx/java:application tenant-management --directory=services/tenant-management
nx g @nx/java:application event-bus --directory=services/event-bus
nx g @nx/java:application configuration --directory=services/configuration
nx g @nx/java:application product-catalog --directory=services/product-catalog
nx g @nx/java:application search-service --directory=services/search-service
```

#### **Step 1.3: Set up Docker Compose for Local Development**

```yaml
# docker-compose.yml
version: "3.8"
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  kafka:
    image: confluentinc/cp-kafka:latest
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    ports:
      - "9092:9092"
    depends_on:
      - zookeeper

  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    ports:
      - "2181:2181"

  opensearch:
    image: opensearchproject/opensearch:2.11.0
    environment:
      - discovery.type=single-node
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"
      - "9600:9600"

volumes:
  postgres_data:
  redis_data:
```

#### **Step 1.4: Create Shared Libraries**

```bash
# Create shared libraries
nx g @nx/java:library common-lib --directory=shared/common-lib
nx g @nx/java:library event-schemas --directory=shared/event-schemas
nx g @nx/java:library database-migrations --directory=shared/database-migrations
```

### **Day 3-4: IAM Service Implementation**

#### **Step 1.5: Implement JWT Authentication**

```java
// services/iam-service/src/main/java/com/ecommerce/iam/auth/JwtService.java
@Service
public class JwtService {

    @Value("${jwt.secret}")
    private String secret;

    @Value("${jwt.expiration}")
    private Long expiration;

    public String generateToken(User user) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("tenantId", user.getTenantId());
        claims.put("userId", user.getId());
        claims.put("roles", user.getRoles());

        return Jwts.builder()
            .setClaims(claims)
            .setSubject(user.getEmail())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + expiration))
            .signWith(SignatureAlgorithm.HS512, secret)
            .compact();
    }

    public Claims extractClaims(String token) {
        return Jwts.parser()
            .setSigningKey(secret)
            .parseClaimsJws(token)
            .getBody();
    }

    public String extractTenantId(String token) {
        Claims claims = extractClaims(token);
        return claims.get("tenantId", String.class);
    }

    public String extractUserId(String token) {
        Claims claims = extractClaims(token);
        return claims.get("userId", String.class);
    }

    public boolean validateToken(String token) {
        try {
            extractClaims(token);
            return true;
        } catch (Exception e) {
            return false;
        }
    }
}
```

#### **Step 1.5.1: Implement OIDC JWKS Endpoints**

```java
// services/iam-service/src/main/java/com/ecommerce/iam/oidc/OidcController.java
@RestController
@RequestMapping("/.well-known")
public class OidcController {

    @GetMapping("/openid_configuration")
    public ResponseEntity<OpenIdConfiguration> getOpenIdConfiguration() {
        OpenIdConfiguration config = OpenIdConfiguration.builder()
            .issuer("http://iam-service:8080")
            .jwksUri("http://iam-service:8080/.well-known/jwks")
            .authorizationEndpoint("http://iam-service:8080/auth/authorize")
            .tokenEndpoint("http://iam-service:8080/auth/token")
            .userinfoEndpoint("http://iam-service:8080/auth/userinfo")
            .build();

        return ResponseEntity.ok(config);
    }

    @GetMapping("/jwks")
    public ResponseEntity<JwksResponse> getJwks() {
        // Return public keys for JWT validation
        List<Jwk> keys = jwkService.getPublicKeys();
        return ResponseEntity.ok(new JwksResponse(keys));
    }
}
```

#### **Step 1.5.2: Implement JWK Service**

```java
// services/iam-service/src/main/java/com/ecommerce/iam/oidc/JwkService.java
@Service
public class JwkService {

    @Value("${jwt.secret}")
    private String secret;

    public List<Jwk> getPublicKeys() {
        // Generate RSA key pair for JWT signing
        KeyPair keyPair = generateKeyPair();
        PublicKey publicKey = keyPair.getPublic();

        // Create JWK from public key
        Jwk jwk = Jwk.builder()
            .kid("ecommerce-key-1")
            .kty("RSA")
            .use("sig")
            .alg("RS256")
            .n(Base64.getUrlEncoder().encodeToString(publicKey.getEncoded()))
            .build();

        return List.of(jwk);
    }

    private KeyPair generateKeyPair() {
        try {
            KeyPairGenerator keyGen = KeyPairGenerator.getInstance("RSA");
            keyGen.initialize(2048);
            return keyGen.generateKeyPair();
        } catch (Exception e) {
            throw new RuntimeException("Failed to generate key pair", e);
        }
    }
}
```

#### **Step 1.6: Implement User Management APIs**

```java
// services/iam-service/src/main/java/com/ecommerce/iam/controller/UserController.java
@RestController
@RequestMapping("/users")
@Validated
public class UserController {

    @GetMapping("/me")
    public ResponseEntity<UserResponse> getCurrentUser(
            @RequestHeader("X-Tenant-Id") String tenantId,
            Authentication authentication) {

        // tenantId comes from JWT token via API Gateway
        User user = userService.findByEmailAndTenantId(
            authentication.getName(), tenantId);

        return ResponseEntity.ok(UserResponse.from(user));
    }

    @PutMapping("/me")
    public ResponseEntity<UserResponse> updateCurrentUser(
            @RequestHeader("X-Tenant-Id") String tenantId,
            @RequestBody @Valid UpdateUserRequest request,
            Authentication authentication) {

        // tenantId comes from JWT token via API Gateway
        User user = userService.updateUser(
            authentication.getName(), tenantId, request);

        return ResponseEntity.ok(UserResponse.from(user));
    }
}
```

#### **Step 1.7: Implement Address Book APIs**

```java
// services/iam-service/src/main/java/com/ecommerce/iam/controller/AddressController.java
@RestController
@RequestMapping("/users/me/addresses")
public class AddressController {

    @GetMapping
    public ResponseEntity<Page<AddressResponse>> getAddresses(
            @RequestHeader("X-Tenant-Id") String tenantId,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            Authentication authentication) {

        // tenantId comes from JWT token via API Gateway
        Page<Address> addresses = addressService.findByUserIdAndTenantId(
            authentication.getName(), tenantId, PageRequest.of(page, size));

        return ResponseEntity.ok(addresses.map(AddressResponse::from));
    }

    @PostMapping
    public ResponseEntity<AddressResponse> createAddress(
            @RequestHeader("X-Tenant-Id") String tenantId,
            @RequestBody @Valid CreateAddressRequest request,
            Authentication authentication) {

        // tenantId comes from JWT token via API Gateway
        Address address = addressService.createAddress(
            authentication.getName(), tenantId, request);

        return ResponseEntity.ok(AddressResponse.from(address));
    }
}
```

### **Day 5: Tenant Management Service**

#### **Step 1.8: Implement Tenant Configuration**

```java
// services/tenant-management/src/main/java/com/ecommerce/tenant/TenantService.java
@Service
public class TenantService {

    public TenantConfig getTenantConfig(String tenantId) {
        return tenantRepository.findByTenantId(tenantId)
            .orElseThrow(() -> new TenantNotFoundException(tenantId));
    }

    public void updateTenantConfig(String tenantId, TenantConfig config) {
        Tenant tenant = tenantRepository.findByTenantId(tenantId)
            .orElseThrow(() -> new TenantNotFoundException(tenantId));

        tenant.updateConfig(config);
        tenantRepository.save(tenant);

        // Publish tenant config changed event
        eventPublisher.publishEvent(new TenantConfigChangedEvent(tenantId, config));
    }
}
```

#### **Step 1.9: Implement Feature Flags**

```java
// services/configuration/src/main/java/com/ecommerce/config/FeatureFlagService.java
@Service
public class FeatureFlagService {

    public boolean isFeatureEnabled(String tenantId, String featureName) {
        TenantConfig config = tenantService.getTenantConfig(tenantId);
        return config.getFeatureFlags().getOrDefault(featureName, false);
    }

    public void setFeatureFlag(String tenantId, String featureName, boolean enabled) {
        TenantConfig config = tenantService.getTenantConfig(tenantId);
        config.getFeatureFlags().put(featureName, enabled);
        tenantService.updateTenantConfig(tenantId, config);
    }
}
```

---

## 📋 **Week 2: Caching, Search & Basic Catalog**

### **Day 6-7: Caching Infrastructure & Search Service**

#### **Step 2.1: Set up Redis Caching**

```java
// services/search-service/src/main/java/com/ecommerce/search/config/RedisConfig.java
@Configuration
@EnableCaching
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }

    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()));

        return RedisCacheManager.builder(factory)
            .cacheDefaults(config)
            .build();
    }
}
```

#### **Step 2.2: Implement Search Suggestions with Caching**

```java
// services/search-service/src/main/java/com/ecommerce/search/service/SearchService.java
@Service
public class SearchService {

    @Cacheable(value = "search-suggestions", key = "#query + '_' + #tenantId")
    public List<SearchSuggestion> getSuggestions(String query, String tenantId) {
        // Build suggestions from product catalog
        List<Product> products = productService.searchProducts(query, tenantId);

        return products.stream()
            .map(product -> SearchSuggestion.builder()
                .text(product.getTitle())
                .type("product")
                .id(product.getId())
                .build())
            .limit(10)
            .collect(Collectors.toList());
    }

    @CacheEvict(value = "search-suggestions", allEntries = true)
    public void evictSearchCache() {
        // Called when products are updated
    }
}
```

#### **Step 2.3: Implement Search API with Performance Budgets**

```java
// services/search-service/src/main/java/com/ecommerce/search/controller/SearchController.java
@RestController
@RequestMapping("/search")
public class SearchController {

    @GetMapping("/suggest")
    public ResponseEntity<List<SearchSuggestion>> getSuggestions(
            @RequestParam String q,
            @RequestHeader("X-Tenant-Id") String tenantId) {

        long startTime = System.currentTimeMillis();

        List<SearchSuggestion> suggestions = searchService.getSuggestions(q, tenantId);

        long duration = System.currentTimeMillis() - startTime;

        // Log performance metrics
        if (duration > 50) {
            log.warn("Search suggestions took {}ms for query: {}", duration, q);
        }

        return ResponseEntity.ok(suggestions);
    }
}
```

### **Day 8-9: Product Catalog Service**

#### **Step 2.4: Implement Product CRUD APIs**

```java
// services/product-catalog/src/main/java/com/ecommerce/catalog/controller/ProductController.java
@RestController
@RequestMapping("/products")
public class ProductController {

    @GetMapping
    public ResponseEntity<Page<ProductResponse>> getProducts(
            @RequestHeader("X-Tenant-Id") String tenantId,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(required = false) String category) {

        // tenantId comes from JWT token via API Gateway
        Page<Product> products = productService.findByTenantId(
            tenantId, category, PageRequest.of(page, size));

        return ResponseEntity.ok(products.map(ProductResponse::from));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ProductResponse> getProduct(
            @PathVariable String id,
            @RequestHeader("X-Tenant-Id") String tenantId) {

        // tenantId comes from JWT token via API Gateway
        Product product = productService.findByIdAndTenantId(id, tenantId);
        return ResponseEntity.ok(ProductResponse.from(product));
    }

    @PostMapping
    public ResponseEntity<ProductResponse> createProduct(
            @RequestHeader("X-Tenant-Id") String tenantId,
            @RequestBody @Valid CreateProductRequest request) {

        // tenantId comes from JWT token via API Gateway
        Product product = productService.createProduct(tenantId, request);
        return ResponseEntity.ok(ProductResponse.from(product));
    }
}
```

#### **Step 2.5: Implement Category Management**

```java
// services/product-catalog/src/main/java/com/ecommerce/catalog/controller/CategoryController.java
@RestController
@RequestMapping("/categories")
public class CategoryController {

    @GetMapping
    public ResponseEntity<List<CategoryResponse>> getCategories(
            @RequestHeader("X-Tenant-Id") String tenantId) {

        // tenantId comes from JWT token via API Gateway
        List<Category> categories = categoryService.findByTenantId(tenantId);
        return ResponseEntity.ok(categories.stream()
            .map(CategoryResponse::from)
            .collect(Collectors.toList()));
    }

    @PostMapping
    public ResponseEntity<CategoryResponse> createCategory(
            @RequestHeader("X-Tenant-Id") String tenantId,
            @RequestBody @Valid CreateCategoryRequest request) {

        // tenantId comes from JWT token via API Gateway
        Category category = categoryService.createCategory(tenantId, request);
        return ResponseEntity.ok(CategoryResponse.from(category));
    }
}
```

### **Day 10: Inter-Service Authentication & API Gateway**

#### **Step 2.6.1: Implement Inter-Service Auth Client**

```java
// shared/common-lib/src/main/java/com/ecommerce/common/auth/InterServiceAuthClient.java
@Component
public class InterServiceAuthClient {

    @Value("${iam.service.url}")
    private String iamServiceUrl;

    private final RestTemplate restTemplate;
    private final JwkService jwkService;

    public boolean validateServiceToken(String token) {
        try {
            // Get JWKS from IAM service
            String jwksUrl = iamServiceUrl + "/.well-known/jwks";
            JwksResponse jwks = restTemplate.getForObject(jwksUrl, JwksResponse.class);

            // Validate token using JWKS
            return jwkService.validateToken(token, jwks.getKeys());
        } catch (Exception e) {
            log.error("Failed to validate service token", e);
            return false;
        }
    }

    public String extractTenantId(String token) {
        // Extract tenantId from validated token
        Claims claims = jwkService.extractClaims(token);
        return claims.get("tenantId", String.class);
    }
}
```

#### **Step 2.6.2: Add Service-to-Service Auth Filter**

```java
// services/product-catalog/src/main/java/com/ecommerce/catalog/filter/ServiceAuthFilter.java
@Component
public class ServiceAuthFilter implements Filter {

    @Autowired
    private InterServiceAuthClient authClient;

    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
                        FilterChain chain) throws IOException, ServletException {

        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String token = extractToken(httpRequest);

        if (token != null && authClient.validateServiceToken(token)) {
            // Extract tenantId and add to request
            String tenantId = authClient.extractTenantId(token);
            httpRequest.setAttribute("tenantId", tenantId);
            chain.doFilter(request, response);
        } else {
            ((HttpServletResponse) response).setStatus(HttpStatus.UNAUTHORIZED.value());
        }
    }
}
```

### **Day 11: API Gateway & Integration**

#### **Step 2.6: Implement API Gateway with Routing**

```java
// services/api-gateway/src/main/java/com/ecommerce/gateway/config/GatewayConfig.java
@Configuration
public class GatewayConfig {

    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("iam-service", r -> r.path("/auth/**", "/users/**")
                .uri("http://iam-service:8080"))
            .route("product-catalog", r -> r.path("/products/**", "/categories/**")
                .uri("http://product-catalog:8080"))
            .route("search-service", r -> r.path("/search/**")
                .uri("http://search-service:8080"))
            .route("tenant-management", r -> r.path("/tenants/**", "/config/**")
                .uri("http://tenant-management:8080"))
            .build();
    }
}
```

#### **Step 2.7: Implement Rate Limiting**

```java
// services/api-gateway/src/main/java/com/ecommerce/gateway/filter/RateLimitFilter.java
@Component
public class RateLimitFilter implements GlobalFilter {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String tenantId = exchange.getRequest().getHeaders().getFirst("X-Tenant-Id");
        String clientId = getClientId(exchange);

        // Check rate limits per tenant
        if (rateLimitService.isRateLimited(tenantId, clientId)) {
            exchange.getResponse().setStatusCode(HttpStatus.TOO_MANY_REQUESTS);
            return exchange.getResponse().setComplete();
        }

        return chain.filter(exchange);
    }
}
```

#### **Step 2.8: Implement Authentication Filter**

```java
// services/api-gateway/src/main/java/com/ecommerce/gateway/filter/AuthFilter.java
@Component
public class AuthFilter implements GlobalFilter {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String path = exchange.getRequest().getPath().value();

        // Skip auth for public endpoints
        if (isPublicEndpoint(path)) {
            return chain.filter(exchange);
        }

        String token = extractToken(exchange);
        if (token == null || !jwtService.validateToken(token)) {
            exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
            return exchange.getResponse().setComplete();
        }

        // Extract tenantId and userId from JWT token (not headers)
        Claims claims = jwtService.extractClaims(token);
        String tenantId = claims.get("tenantId", String.class);
        String userId = claims.get("userId", String.class);

        // Add extracted info to headers for downstream services
        exchange.getRequest().mutate()
            .header("X-User-Id", userId)
            .header("X-Tenant-Id", tenantId)
            .build();

        return chain.filter(exchange);
    }
}
```

---

## 🧪 **Testing & Validation**

### **Step 3.1: Create Integration Tests**

```java
// services/iam-service/src/test/java/com/ecommerce/iam/integration/AuthIntegrationTest.java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@TestPropertySource(properties = {
    "spring.datasource.url=jdbc:h2:mem:testdb",
    "spring.jpa.hibernate.ddl-auto=create-drop"
})
class AuthIntegrationTest {

    @Test
    void shouldAuthenticateUserWithValidCredentials() {
        // Given
        LoginRequest request = new LoginRequest("user@example.com", "password");

        // When
        ResponseEntity<LoginResponse> response = restTemplate.postForEntity(
            "/auth/login", request, LoginResponse.class);

        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
        assertThat(response.getBody().getToken()).isNotNull();
        assertThat(response.getBody().getTenantId()).isEqualTo("tenant-1");
    }
}
```

### **Step 3.2: Create Performance Tests**

```java
// services/search-service/src/test/java/com/ecommerce/search/performance/SearchPerformanceTest.java
@SpringBootTest
class SearchPerformanceTest {

    @Test
    void searchSuggestionsShouldMeetPerformanceBudget() {
        // Given
        String query = "laptop";
        String tenantId = "tenant-1";

        // When
        long startTime = System.currentTimeMillis();
        List<SearchSuggestion> suggestions = searchService.getSuggestions(query, tenantId);
        long duration = System.currentTimeMillis() - startTime;

        // Then
        assertThat(duration).isLessThan(50); // P95 budget
        assertThat(suggestions).isNotEmpty();
    }
}
```

---

## 🚀 **Deployment & CI/CD**

### **Step 4.1: Set up Jib for Containerization**

```gradle
// services/api-gateway/build.gradle
plugins {
    id 'org.springframework.boot' version '3.2.0'
    id 'io.spring.dependency-management' version '1.1.4'
    id 'com.google.cloud.tools.jib' version '3.4.0'
}

jib {
    to {
        image = 'ecommerce/api-gateway:latest'
    }
    container {
        jvmFlags = ['-Xms256m', '-Xmx512m']
        ports = ['8080']
        environment = [
            'SPRING_PROFILES_ACTIVE': 'docker'
        ]
    }
}
```

### **Step 4.2: Create GitHub Actions Workflow**

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      api-gateway: ${{ steps.changes.outputs.api-gateway }}
      iam-service: ${{ steps.changes.outputs.iam-service }}
      product-catalog: ${{ steps.changes.outputs.product-catalog }}
      search-service: ${{ steps.changes.outputs.search-service }}
    steps:
      - uses: actions/checkout@v3
      - uses: dorny/paths-filter@v2
        id: changes
        with:
          filters: |
            api-gateway:
              - 'services/api-gateway/**'
              - 'shared/**'
            iam-service:
              - 'services/iam-service/**'
              - 'shared/**'
            product-catalog:
              - 'services/product-catalog/**'
              - 'shared/**'
            search-service:
              - 'services/search-service/**'
              - 'shared/**'

  build-and-test:
    needs: detect-changes
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [api-gateway, iam-service, product-catalog, search-service]
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: "17"
          distribution: "temurin"

      - name: Build and test
        if: needs.detect-changes.outputs[matrix.service] == 'true'
        run: |
          cd services/${{ matrix.service }}
          ./gradlew build test

      - name: Build Docker image
        if: needs.detect-changes.outputs[matrix.service] == 'true'
        run: |
          cd services/${{ matrix.service }}
          ./gradlew jib
```

---

## 📊 **Monitoring & Observability**

### **Step 5.1: Set up OpenTelemetry**

```java
// services/api-gateway/src/main/java/com/ecommerce/gateway/config/TelemetryConfig.java
@Configuration
public class TelemetryConfig {

    @Bean
    public OpenTelemetry openTelemetry() {
        return OpenTelemetrySdk.builder()
            .setTracerProvider(
                SdkTracerProvider.builder()
                    .addSpanProcessor(BatchSpanProcessor.builder(
                        OtlpGrpcSpanExporter.builder()
                            .setEndpoint("http://jaeger:14250")
                            .build())
                        .build())
                    .build())
            .buildAndRegisterGlobal();
    }
}
```

### **Step 5.2: Add Health Checks**

```java
// services/api-gateway/src/main/java/com/ecommerce/gateway/health/GatewayHealthIndicator.java
@Component
public class GatewayHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        // Check downstream services
        boolean iamHealthy = checkServiceHealth("iam-service");
        boolean catalogHealthy = checkServiceHealth("product-catalog");

        if (iamHealthy && catalogHealthy) {
            return Health.up()
                .withDetail("iam-service", "UP")
                .withDetail("product-catalog", "UP")
                .build();
        } else {
            return Health.down()
                .withDetail("iam-service", iamHealthy ? "UP" : "DOWN")
                .withDetail("product-catalog", catalogHealthy ? "UP" : "DOWN")
                .build();
        }
    }
}
```

---

## ✅ **Phase 0 Success Criteria**

### **Functional Requirements:**

- [ ] API Gateway routes requests correctly
- [ ] IAM service issues JWT tokens with tenantId
- [ ] User can create/update profile and addresses
- [ ] Product catalog returns products by category
- [ ] Search suggestions return results in <50ms
- [ ] Tenant isolation enforced at all layers

### **Performance Requirements:**

- [ ] Search suggestions P95 ≤ 50ms
- [ ] Product catalog P95 ≤ 120ms
- [ ] API Gateway P95 ≤ 100ms
- [ ] Redis cache hit rate > 90%

### **Technical Requirements:**

- [ ] One-command local stack startup
- [ ] All services containerized with Jib
- [ ] CI/CD pipeline detects changes correctly
- [ ] Health checks for all services
- [ ] Distributed tracing working
- [ ] Rate limiting functional

### **Security Requirements:**

- [ ] JWT tokens include tenantId and roles (signed, tamper-proof)
- [ ] API Gateway extracts tenantId from JWT token
- [ ] Services receive tenantId via headers (from JWT extraction)
- [ ] OIDC JWKS endpoints functional (/.well-known/jwks)
- [ ] Inter-service authentication working
- [ ] Service-to-service calls validated with JWKS
- [ ] RBAC enforced on admin endpoints
- [ ] Tenant isolation at database level
- [ ] Rate limiting per tenant

---

## 🚀 **Next Steps After Phase 0**

Once Phase 0 is complete, you'll be ready for:

- **Phase 1**: Cart, Checkout, and Order Management
- **Phase 2**: Payment integration and notifications
- **Phase 3**: Hyperlocal dispatch for alcohol delivery
- **Phase 4**: Advanced features and optimization

The foundation you build in Phase 0 will support all three verticals (Marketplace, Sarees, Alcohol) with proper multi-tenancy, performance, and scalability.

---

## 🛠️ **Development Commands**

### **Local Development:**

```bash
# Start infrastructure
docker-compose up -d

# Start all services
nx run-many --target=serve --all

# Build specific service
nx build api-gateway

# Test specific service
nx test iam-service

# Build Docker image
nx run api-gateway:jib
```

### **Database Migrations:**

```bash
# Run migrations
nx run database-migrations:flywayMigrate

# Create new migration
nx run database-migrations:flywayInfo
```

### **Monitoring:**

```bash
# Check service health
curl http://localhost:8080/actuator/health

# View logs
docker-compose logs -f api-gateway

# Check Redis
redis-cli monitor
```

This Phase 0 implementation provides a solid foundation for your composable commerce platform with proper multi-tenancy, performance, and scalability built in from the start!
