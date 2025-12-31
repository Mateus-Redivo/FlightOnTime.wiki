# 🏗️ Arquitetura do FlightOnTime

O FlightOnTime foi projetado para ser no possivel  **escalável**, **resiliente** e **fácil de realizar manutenção**.

---

## 📐 Visão Geral da Arquitetura

O FlightOnTime utiliza uma **arquitetura de microserviços** com 3 camadas principais:

```
┌──────────────────────────────────────────────────────────────────┐
│                          CLIENTE                                 │
│       (Frontend Web, Mobile App, Postman, cURL, etc)            │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             │ HTTP REST
                             │ POST /api/v1/predict
                             │ JSON Request
                             │
                             ↓
┌──────────────────────────────────────────────────────────────────┐
│                    CAMADA 1: API JAVA                            │
│                   (Spring Boot 3.2.12)                           │
│                                                                   │
│  ┌────────────┐   ┌─────────────┐   ┌──────────────┐           │
│  │ Controller │ → │  Service    │ → │ RestTemplate │           │
│  │ @RestCtrl  │   │ @Service    │   │ HTTP Client  │           │
│  └────────────┘   └─────────────┘   └──────────────┘           │
│                                                                   │
│  Responsabilidades:                                              │
│  ✅ Validação de entrada (Bean Validation)                      │
│  ✅ Autenticação e autorização                                  │
│  ✅ Rate limiting                                                │
│  ✅ Logging de auditoria                                         │
│  ✅ Transformação de DTOs                                        │
│  ✅ Exception handling global                                    │
│                                                                   │
│  Porta: 8080                                                     │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             │ HTTP Internal
                             │ POST http://ml-wrapper:5000/predict
                             │
                             ↓
┌──────────────────────────────────────────────────────────────────┐
│                 CAMADA 2: ML WRAPPER                             │
│                    (Flask 3.0 + Python 3.11)                     │
│                                                                   │
│  ┌────────────┐   ┌──────────────┐   ┌──────────────┐          │
│  │   Routes   │ → │  Validators  │ → │  ML Client   │          │
│  │ @app.route │   │  Pydantic    │   │  requests    │          │
│  └────────────┘   └──────────────┘   └──────────────┘          │
│                                                                   │
│  Responsabilidades:                                              │
│  ✅ Adapter entre Java e Python                                 │
│  ✅ Feature engineering adicional                                │
│  ✅ Retry logic com backoff exponencial                          │
│  ✅ Circuit breaker pattern                                      │
│  ✅ Caching de resultados                                        │
│  ✅ Logging estruturado                                          │
│                                                                   │
│  Porta: 5000                                                     │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             │ HTTP Internal
                             │ POST http://ml-service:8001/predict
                             │
                             ↓
┌──────────────────────────────────────────────────────────────────┐
│                 CAMADA 3: SERVIÇO ML                             │
│                    (Python 3.11 + scikit-learn)                  │
│                                                                   │
│  ┌────────────┐   ┌──────────────┐   ┌──────────────┐          │
│  │  Endpoint  │ → │ Model Loader │ → │  Inference   │          │
│  │  FastAPI   │   │ joblib.load  │   │ predict_proba│          │
│  └────────────┘   └──────────────┘   └──────────────┘          │
│                                                                   │
│  Responsabilidades:                                              │
│  ✅ Carregar modelo treinado (Random Forest / CatBoost)         │
│  ✅ Feature scaling (StandardScaler)                             │
│  ✅ Predição + probabilidades                                    │
│  ✅ Monitoramento de performance                                 │
│  ✅ Model versioning                                             │
│                                                                   │
│  Porta: 8001 (produção) ou 8000 (mock)                          │
└──────────────────────────────────────────────────────────────────┘
```

---

## 🎯 Princípios Arquiteturais

### 1. **Separation of Concerns** (Separação de Responsabilidades)

Cada camada tem uma responsabilidade bem definida:

| Camada | Responsabilidade | Tecnologia |
|--------|------------------|------------|
| **API Java** | Gateway, validação, segurança | Spring Boot 3.2.12 |
| **ML Wrapper** | Adapter, retry logic, resilience | Flask 3.0 |
| **ML Service** | Inferência, modelo, predição | scikit-learn 1.3 |

### 2. **Single Responsibility Principle** (SRP)

Cada classe/módulo tem UMA razão para mudar:

```java
// ❌ ERRADO: Classe faz tudo
public class PredictionController {
    public ResponseEntity<Object> predict(Request req) {
        // Valida
        // Chama ML
        // Transforma resposta
        // Loga
        // Retorna
    }
}

// ✅ CORRETO: Responsabilidades separadas
@RestController
public class PredictionController {
    private final PredictionService service;
    
    public ResponseEntity<FlightPredictionResponseDTO> predict(
        @Valid FlightPredictionRequestDTO request
    ) {
        return service.predict(request);
    }
}

@Service
public class PredictionService {
    private final MLWrapperClient mlClient;
    
    public ResponseEntity<FlightPredictionResponseDTO> predict(...) {
        // Chama ML
        // Transforma resposta
    }
}
```

### 3. **Dependency Inversion** (Inversão de Dependências)

Dependa de abstrações, não de implementações:

```java
// Interface (abstração)
public interface MLClient {
    MLResponse predict(MLRequest request);
}

// Implementação
@Component
public class RestTemplateMLClient implements MLClient {
    @Override
    public MLResponse predict(MLRequest request) {
        // RestTemplate...
    }
}

// Serviço depende da ABSTRAÇÃO
@Service
public class PredictionService {
    private final MLClient mlClient;  // Abstração, não implementação
    
    public PredictionService(MLClient mlClient) {
        this.mlClient = mlClient;
    }
}
```

### 4. **Resilience Patterns** (Padrões de Resiliência)

#### Retry Logic

```python
# mlwrapper/app/ml_client.py
def predict_with_retry(data, max_retries=3):
    for attempt in range(max_retries):
        try:
            response = requests.post(ML_SERVICE_URL, json=data, timeout=5)
            return response.json()
        except requests.Timeout:
            if attempt < max_retries - 1:
                time.sleep(2 ** attempt)  # Backoff exponencial
            else:
                raise
```

#### Circuit Breaker

```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.last_failure_time = None
        self.state = 'CLOSED'  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, func):
        if self.state == 'OPEN':
            if time.time() - self.last_failure_time > self.timeout:
                self.state = 'HALF_OPEN'
            else:
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = func()
            self.reset()
            return result
        except Exception as e:
            self.record_failure()
            raise
```

### 5. **API First Design**

Contrato da API definido primeiro (OpenAPI 3.0):

```yaml
# swagger.yaml
paths:
  /api/v1/predict:
    post:
      summary: Predizer atraso de voo
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/FlightPredictionRequest'
      responses:
        '200':
          description: Predição realizada com sucesso
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/FlightPredictionResponse'
```

---

## 🔄 Fluxo de Dados Detalhado

### Cenário: Predição de Voo GRU → GIG

#### 1️⃣ Cliente → API Java (8080)

```http
POST http://localhost:8080/api/v1/predict HTTP/1.1
Content-Type: application/json

{
  "flightNumber": "LA3000",
  "companyName": "LATAM",
  "flightOrigin": "GRU",
  "flightDestination": "GIG",
  "flightDepartureDate": "2026-02-10T08:00:00",
  "flightDistance": 350
}
```

**Processamento no Controller:**

```java
@PostMapping("/predict")
public ResponseEntity<FlightPredictionResponseDTO> predict(
    @Valid @RequestBody FlightPredictionRequestDTO request  // ✅ Validação automática
) {
    log.info("Received prediction request for flight {}", request.getFlightNumber());
    return predictionService.predict(request);
}
```

**Validações aplicadas:**

- ✅ `flightNumber`: NotBlank, Pattern("[A-Z]{2}[0-9]{3,4}")
- ✅ `companyName`: NotBlank
- ✅ `flightOrigin`: Size(3,3) + Pattern("[A-Z]{3}")
- ✅ `flightDestination`: Size(3,3) + Pattern("[A-Z]{3}")
- ✅ `flightDepartureDate`: NotNull, FutureOrPresent
- ✅ `flightDistance`: Positive

---

#### 2️⃣ API Java → ML Wrapper (5000)

```java
// PredictionService.java
MLServiceResponseDTO mlResponse = restTemplate.postForObject(
    mlWrapperUrl + "/predict",
    mlRequest,
    MLServiceResponseDTO.class
);
```

**Request transformado:**

```json
{
  "flight_number": "LA3000",
  "company_name": "LATAM",
  "flight_origin": "GRU",
  "flight_destination": "GIG",
  "flight_departure_date": "2026-02-10T08:00:00",
  "flight_distance": 350
}
```

**Processamento no Flask:**

```python
@app.route('/predict', methods=['POST'])
def predict():
    # Validar com Pydantic
    request_data = PredictionRequest(**request.get_json())
    
    # Feature engineering
    enhanced_data = add_features(request_data)
    
    # Chamar ML com retry
    ml_response = ml_client.predict_with_retry(enhanced_data)
    
    return jsonify(ml_response)
```

---

#### 3️⃣ ML Wrapper → ML Service (8001)

```python
# ml_client.py
response = requests.post(
    f'{ML_SERVICE_URL}/predict',
    json=payload,
    timeout=5
)
```

**Payload enviado:**

```json
{
  "features": [
    0.5,      // flight_distance_normalized
    0.8,      // hour_of_day_normalized
    1,        // is_domestic
    0.2,      // company_delay_rate
    0.3       // route_delay_rate
  ]
}
```

**Processamento no ML Service:**

```python
# ml_service/app.py
@app.post("/predict")
def predict(request: PredictionRequest):
    # Carregar modelo
    model = load_model()
    
    # Feature scaling
    features_scaled = scaler.transform([request.features])
    
    # Predição
    prediction = model.predict(features_scaled)[0]
    probability = model.predict_proba(features_scaled)[0][1]
    
    return {
        "prediction": "ON_TIME" if prediction == 0 else "DELAYED",
        "probability": float(probability)
    }
```

**Resposta do ML:**

```json
{
  "prediction": "ON_TIME",
  "probability": 0.92
}
```

---

#### 4️⃣ Resposta Retorna (ML → Wrapper → Java → Cliente)

**ML Wrapper enriquece resposta:**

```python
return {
    "prediction": ml_response["prediction"],
    "confidence": calculate_confidence(ml_response["probability"]),
    "probability": ml_response["probability"],
    "flight_number": request_data.flight_number,
    "timestamp": datetime.utcnow().isoformat()
}
```

**API Java transforma para DTO:**

```java
return FlightPredictionResponseDTO.builder()
    .prediction(FlightPrediction.valueOf(mlResponse.getPrediction()))
    .confidence(mlResponse.getConfidence())
    .probability(mlResponse.getProbability())
    .flightNumber(request.getFlightNumber())
    .timestamp(LocalDateTime.now())
    .build();
```

**Cliente recebe:**

```json
{
  "prediction": "ON_TIME",
  "confidence": "HIGH",
  "probability": 0.92,
  "flightNumber": "LA3000",
  "timestamp": "2025-12-30T21:15:00Z"
}
```

**Total de latência:**

- 🕐 Java validation: ~2ms
- 🕑 Java → Wrapper: ~5ms
- 🕒 Wrapper → ML: ~10ms
- 🕓 ML inference: ~20ms
- 🕔 Wrapper → Java: ~5ms
- 🕕 Java → Cliente: ~3ms
- ⏱️ **Total: ~45-55ms**

---

## 🧩 Componentes Detalhados

### API Java (Spring Boot)

#### Estrutura de Pacotes

```
com.backend.fot/
├── FotApplication.java          # Main class
├── controller/
│   └── PredictionController.java
├── service/
│   └── PredictionService.java
├── dto/
│   ├── FlightPredictionRequestDTO.java
│   ├── FlightPredictionResponseDTO.java
│   └── MLServiceResponseDTO.java
├── enums/
│   ├── FlightPrediction.java    # ON_TIME, DELAYED
│   └── ConfidenceLevel.java     # LOW, MEDIUM, HIGH
├── exception/
│   ├── GlobalExceptionHandler.java
│   └── MLServiceException.java
└── config/
    ├── RestTemplateConfig.java
    └── SwaggerConfig.java
```

#### Principais Dependências

```xml
<dependencies>
    <!-- Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    
    <!-- Validation -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    
    <!-- Swagger -->
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
        <version>2.2.0</version>
    </dependency>
    
    <!-- Lombok -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    
    <!-- Testing -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

### ML Wrapper (Flask)

#### Estrutura de Arquivos

```
mlwrapper/
├── app/
│   ├── __init__.py
│   ├── main.py                  # Flask app
│   ├── routes.py                # Endpoints
│   ├── ml_client.py             # Cliente HTTP para ML
│   ├── validators.py            # Validação Pydantic
│   └── config.py                # Configurações
├── tests/
│   ├── test_routes.py
│   ├── test_ml_client.py
│   ├── test_validators.py
│   └── test_prediction_integration.py
├── requirements.txt
└── Dockerfile
```

#### Principais Dependências

```txt
Flask==3.0.0
gunicorn==21.2.0
requests==2.31.0
pydantic==2.5.0
pytest==7.4.3
pytest-cov==4.1.0
python-dotenv==1.0.0
```

---

### ML Service

#### Estrutura

```
ml-service-mock/
├── app.py                       # FastAPI app
├── model/
│   ├── model.pkl                # Random Forest serializado
│   └── scaler.pkl               # StandardScaler serializado
└── requirements.txt

modelos-ml/  (produção)
├── notebooks/
│   ├── scrap_voos.ipynb         # Coleta de dados
│   ├── Limpeza_dos_dados_ANAC.ipynb
│   └── Treinamento_RF.ipynb     # Training pipeline
└── models/
    └── random_forest_model.pkl
```

---

## 🌐 Comunicação entre Serviços

### Protocolo HTTP REST

Todos os serviços se comunicam via HTTP REST com JSON:

```
┌─────────┐   HTTP/1.1    ┌──────────┐   HTTP/1.1   ┌──────────┐
│ Cliente │ ────────────→ │   Java   │ ───────────→ │  Flask   │
│         │ ←──────────── │ :8080    │ ←─────────── │  :5000   │
└─────────┘   JSON        └──────────┘   JSON       └──────────┘
                                              │
                                              │ HTTP/1.1
                                              │ JSON
                                              ↓
                                        ┌──────────┐
                                        │ ML Svc   │
                                        │ :8001    │
                                        └──────────┘
```

### Docker Networking

```yaml
# docker-compose.yml
networks:
  fot-network:
    driver: bridge

services:
  fot-api:
    networks:
      - fot-network
    depends_on:
      - ml-wrapper
  
  ml-wrapper:
    networks:
      - fot-network
    depends_on:
      - ml-service-mock
  
  ml-service-mock:
    networks:
      - fot-network
```

**DNS Automático**: Docker resolve `ml-wrapper` → IP do container

---

## 📊 Padrões de Design Utilizados

### 1. **Adapter Pattern**

ML Wrapper atua como adapter entre Java e Python:

```
┌────────────┐
│    Java    │ ──→ Interface Java (JSON)
└────────────┘
      ↓
┌────────────┐
│  Adapter   │ ──→ Transforma para formato Python
│ (Wrapper)  │
└────────────┘
      ↓
┌────────────┐
│   Python   │ ──→ Modelo ML
└────────────┘
```

### 2. **DTO Pattern**

Transferência de dados entre camadas via objetos imutáveis:

```java
@Data
@Builder
public class FlightPredictionResponseDTO {
    private FlightPrediction prediction;
    private String confidence;
    private Double probability;
    private String flightNumber;
    private LocalDateTime timestamp;
}
```

### 3. **Exception Handler Pattern**

Tratamento centralizado de exceções:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(...) {
        // Retorna 400 com detalhes
    }
    
    @ExceptionHandler(MLServiceException.class)
    public ResponseEntity<ErrorResponse> handleMLError(...) {
        // Retorna 503 com mensagem
    }
}
```

---

## 🚀 Escalabilidade

### Horizontal Scaling

```bash
# Escalar ML Wrapper para 3 réplicas
docker compose up -d --scale ml-wrapper=3

# Load balancer automaticamente distribui
```

### Vertical Scaling

```yaml
# docker-compose.yml
services:
  ml-wrapper:
    deploy:
      resources:
        limits:
          cpus: '4.0'      # 4 cores
          memory: 8G       # 8GB RAM
```

---

## 📚 Próximos Passos

- **[Fluxo de Dados](Fluxo-de-Dados)** - Diagramas detalhados de sequência
- **[Microserviços](Microserviços)** - Deep dive em cada serviço
- **[API Java](API-Java-Spring-Boot)** - Detalhes do Spring Boot

---

<div align="center">

**[⬅️ Guia de Instalação](Guia-de-Instalação)** | **[Home](Home)** | **[Próximo: Fluxo de Dados ➡️](Fluxo-de-Dados)**

</div>
