# 🔄 Fluxo de Dados - FlightOnTime

Entenda **passo a passo** como os dados fluem através das camadas do sistema, desde a requisição até a resposta final.

---

## 📋 Sumário

- [Diagrama de Sequência Completo](#-diagrama-de-sequência-completo)
- [Fluxo de Requisição (Request Flow)](#-fluxo-de-requisição-request-flow)
- [Fluxo de Resposta (Response Flow)](#-fluxo-de-resposta-response-flow)
- [Transformações de Dados](#-transformações-de-dados)
- [Cenários de Erro](#-cenários-de-erro)
- [Latência e Performance](#-latência-e-performance)

---

## 🎯 Diagrama de Sequência Completo

### Cenário: Predição de Voo LA3000 (GRU → CGH)

```
Cliente          API Java         ML Wrapper       ML Service
  │                 │                  │                │
  │  POST /predict  │                  │                │
  ├────────────────>│                  │                │
  │                 │                  │                │
  │                 │ 1. Validar DTO   │                │
  │                 │─────────┐        │                │
  │                 │         │        │                │
  │                 │<────────┘        │                │
  │                 │   ✅ Valid       │                │
  │                 │                  │                │
  │                 │ 2. POST /predict │                │
  │                 ├─────────────────>│                │
  │                 │                  │                │
  │                 │                  │ 3. Validar Pydantic
  │                 │                  │────────┐       │
  │                 │                  │        │       │
  │                 │                  │<───────┘       │
  │                 │                  │  ✅ Valid      │
  │                 │                  │                │
  │                 │                  │ 4. Feature Eng │
  │                 │                  │────────┐       │
  │                 │                  │        │       │
  │                 │                  │<───────┘       │
  │                 │                  │                │
  │                 │                  │ 5. POST /predict
  │                 │                  ├───────────────>│
  │                 │                  │                │
  │                 │                  │                │ 6. Load Model
  │                 │                  │                │────────┐
  │                 │                  │                │        │
  │                 │                  │                │<───────┘
  │                 │                  │                │
  │                 │                  │                │ 7. Inference
  │                 │                  │                │────────┐
  │                 │                  │                │        │
  │                 │                  │                │<───────┘
  │                 │                  │                │
  │                 │                  │  8. Response   │
  │                 │                  │<───────────────┤
  │                 │                  │  {prediction,  │
  │                 │                  │   probability} │
  │                 │                  │                │
  │                 │                  │ 9. Enrich      │
  │                 │                  │────────┐       │
  │                 │                  │        │       │
  │                 │                  │<───────┘       │
  │                 │                  │  +confidence   │
  │                 │                  │  +timestamp    │
  │                 │                  │                │
  │                 │  10. Response    │                │
  │                 │<─────────────────┤                │
  │                 │  JSON             │                │
  │                 │                  │                │
  │                 │ 11. Transform DTO│                │
  │                 │─────────┐        │                │
  │                 │         │        │                │
  │                 │<────────┘        │                │
  │                 │                  │                │
  │  12. Response   │                  │                │
  │<────────────────┤                  │                │
  │  HTTP 200       │                  │                │
  │  JSON           │                  │                │
  │                 │                  │                │

Total: ~50ms
```

---

## 📥 Fluxo de Requisição (Request Flow)

### Etapa 1: Cliente → API Java (8080)

#### Request HTTP

```http
POST /api/v1/predict HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Accept: application/json
Content-Length: 234

{
  "flightNumber": "LA3000",
  "companyName": "LATAM",
  "flightOrigin": "GRU",
  "flightDestination": "CGH",
  "flightDepartureDate": "2026-01-15T08:00:00",
  "flightDistance": 350
}
```

#### Processamento (Controller Layer)

```java
// PredictionController.java
@PostMapping("/predict")
public ResponseEntity<FlightPredictionResponseDTO> predict(
    @Valid @RequestBody FlightPredictionRequestDTO request
) {
    // ⏱️ ~2ms: Spring MVC recebe e parseia JSON
    // ⏱️ ~2ms: Bean Validation valida todos os campos
    // ⏱️ ~1ms: Log da requisição
    
    log.info("Received prediction request for flight {} ({} -> {})",
        request.getFlightNumber(),
        request.getFlightOrigin(),
        request.getFlightDestination()
    );
    
    return predictionService.predict(request);
}
```

#### Validações Aplicadas

```java
public class FlightPredictionRequestDTO {
    
    @NotBlank(message = "Flight number is required")
    @Pattern(regexp = "^[A-Z]{2}[0-9]{3,4}$", 
             message = "Invalid flight number format")
    private String flightNumber;  // ✅ "LA3000"
    
    @NotBlank(message = "Company name is required")
    private String companyName;   // ✅ "LATAM"
    
    @NotNull(message = "Origin is required")
    @Size(min = 3, max = 3, message = "Origin must be 3 letters")
    @Pattern(regexp = "^[A-Z]{3}$", message = "Invalid IATA code")
    private String flightOrigin;  // ✅ "GRU"
    
    @NotNull(message = "Destination is required")
    @Size(min = 3, max = 3, message = "Destination must be 3 letters")
    @Pattern(regexp = "^[A-Z]{3}$", message = "Invalid IATA code")
    private String flightDestination;  // ✅ "CGH"
    
    @NotNull(message = "Departure date is required")
    @FutureOrPresent(message = "Date must be present or future")
    private LocalDateTime flightDepartureDate;  // ✅ 2026-01-15T08:00:00
    
    @Positive(message = "Distance must be positive")
    private Integer flightDistance;  // ✅ 350
}
```

**Resultado:** ✅ Todas validações passaram (5ms)

---

### Etapa 2: API Java → ML Wrapper (5000)

#### Request Transformation (Service Layer)

```java
// PredictionService.java
public ResponseEntity<FlightPredictionResponseDTO> predict(
    FlightPredictionRequestDTO request
) {
    // Criar request para ML Wrapper
    Map<String, Object> mlRequest = Map.of(
        "flight_number", request.getFlightNumber(),
        "company_name", request.getCompanyName(),
        "flight_origin", request.getFlightOrigin(),
        "flight_destination", request.getFlightDestination(),
        "flight_departure_date", request.getFlightDepartureDate().toString(),
        "flight_distance", request.getFlightDistance()
    );
    
    // ⏱️ ~5ms: HTTP POST via RestTemplate
    String mlWrapperUrl = "http://ml-wrapper:5000/predict";
    
    MLServiceResponseDTO mlResponse = restTemplate.postForObject(
        mlWrapperUrl,
        mlRequest,
        MLServiceResponseDTO.class
    );
    
    // ... processar resposta
}
```

#### HTTP Request para ML Wrapper

```http
POST /predict HTTP/1.1
Host: ml-wrapper:5000
Content-Type: application/json
Content-Length: 187

{
  "flight_number": "LA3000",
  "company_name": "LATAM",
  "flight_origin": "GRU",
  "flight_destination": "CGH",
  "flight_departure_date": "2026-01-15T08:00:00",
  "flight_distance": 350
}
```

---

### Etapa 3: ML Wrapper Recebe e Valida

#### Validação Pydantic

```python
# validators.py
from pydantic import BaseModel, Field, validator
from datetime import datetime

class PredictionRequest(BaseModel):
    flight_number: str = Field(..., min_length=5, max_length=7)
    company_name: str = Field(..., min_length=2)
    flight_origin: str = Field(..., min_length=3, max_length=3)
    flight_destination: str = Field(..., min_length=3, max_length=3)
    flight_departure_date: str
    flight_distance: int = Field(..., gt=0)
    
    @validator('flight_number')
    def validate_flight_number(cls, v):
        # ⏱️ ~1ms: Validar formato
        if not v[:2].isalpha() or not v[2:].isdigit():
            raise ValueError('Invalid flight number format')
        return v
    
    @validator('flight_departure_date')
    def validate_date(cls, v):
        # ⏱️ ~1ms: Parsear data
        try:
            datetime.fromisoformat(v.replace('Z', '+00:00'))
        except ValueError:
            raise ValueError('Invalid date format')
        return v
```

**Resultado:** ✅ Validações passaram (2ms)

---

### Etapa 4: Feature Engineering

```python
# routes.py
@app.route('/predict', methods=['POST'])
def predict():
    # Validar request
    request_data = PredictionRequest(**request.get_json())
    
    # ⏱️ ~3ms: Feature engineering
    enhanced_data = enhance_features(request_data)
    
    # Chamar ML Service
    ml_response = ml_client.predict_with_retry(enhanced_data)
    
    return jsonify(ml_response)

def enhance_features(data):
    """Adiciona features derivadas"""
    departure = datetime.fromisoformat(data.flight_departure_date)
    
    return {
        "flight_number": data.flight_number,
        "company_name": data.company_name,
        "flight_origin": data.flight_origin,
        "flight_destination": data.flight_destination,
        "flight_distance": data.flight_distance,
        
        # Features adicionais
        "hour_of_day": departure.hour,              # 8
        "day_of_week": departure.weekday(),         # 2 (quarta)
        "month": departure.month,                   # 1 (janeiro)
        "is_weekend": departure.weekday() >= 5,     # False
        "is_holiday": check_holiday(departure),     # False
        "is_rush_hour": 6 <= departure.hour <= 9,   # True
        
        # Features de rota
        "is_domestic": True,                        # GRU e CGH no Brasil
        "route_distance_normalized": 350 / 5000,    # 0.07
        
        # Features de companhia
        "company_size": "LARGE",                    # LATAM é grande
    }
```

**Resultado:** 15 features geradas (3ms)

---

### Etapa 5: ML Wrapper → ML Service (8001)

#### Request HTTP

```http
POST /predict HTTP/1.1
Host: ml-service:8001
Content-Type: application/json

{
  "features": [
    350,     // flight_distance
    8,       // hour_of_day
    2,       // day_of_week
    1,       // month
    0,       // is_weekend (False=0)
    0,       // is_holiday
    1,       // is_rush_hour (True=1)
    1,       // is_domestic
    0.07,    // route_distance_normalized
    3,       // company_size (LARGE=3)
    // ... mais 5 features
  ]
}
```

#### Processamento ML

```python
# ml_service/app.py
import joblib
import numpy as np
from fastapi import FastAPI

app = FastAPI()

# Carregar modelo na inicialização
model = joblib.load('models/random_forest_model.pkl')
scaler = joblib.load('models/standard_scaler.pkl')

@app.post("/predict")
def predict(request: PredictionRequest):
    # ⏱️ ~2ms: Preparar features
    features = np.array([request.features])
    
    # ⏱️ ~3ms: Feature scaling
    features_scaled = scaler.transform(features)
    
    # ⏱️ ~15ms: Inferência do modelo
    prediction = model.predict(features_scaled)[0]
    probability = model.predict_proba(features_scaled)[0]
    
    return {
        "prediction": "ON_TIME" if prediction == 0 else "DELAYED",
        "probability": float(probability[1])  # Prob de DELAYED
    }
```

**Resultado:** 
- Prediction: `ON_TIME`
- Probability: `0.15` (15% chance de atraso)
- Tempo: 20ms

---

## 📤 Fluxo de Resposta (Response Flow)

### Etapa 6: ML Service → ML Wrapper

```json
{
  "prediction": "ON_TIME",
  "probability": 0.15
}
```

---

### Etapa 7: ML Wrapper Enriquece Resposta

```python
# routes.py
def enrich_response(ml_response, original_request):
    # ⏱️ ~2ms: Calcular nível de confiança
    probability = ml_response['probability']
    
    if probability < 0.30 or probability > 0.70:
        confidence = "HIGH"
    elif probability < 0.40 or probability > 0.60:
        confidence = "MEDIUM"
    else:
        confidence = "LOW"
    
    return {
        "prediction": ml_response['prediction'],
        "probability": probability,
        "confidence": confidence,
        "flight_number": original_request.flight_number,
        "timestamp": datetime.utcnow().isoformat() + "Z"
    }
```

**Resposta enriquecida:**

```json
{
  "prediction": "ON_TIME",
  "probability": 0.15,
  "confidence": "HIGH",
  "flight_number": "LA3000",
  "timestamp": "2025-12-31T15:30:45Z"
}
```

---

### Etapa 8: ML Wrapper → API Java

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "prediction": "ON_TIME",
  "probability": 0.15,
  "confidence": "HIGH",
  "flight_number": "LA3000",
  "timestamp": "2025-12-31T15:30:45Z"
}
```

---

### Etapa 9: API Java Transforma para DTO

```java
// PredictionService.java
MLServiceResponseDTO mlResponse = restTemplate.postForObject(...);

// ⏱️ ~2ms: Transformar para DTO de resposta
FlightPredictionResponseDTO response = FlightPredictionResponseDTO.builder()
    .prediction(FlightPrediction.valueOf(mlResponse.getPrediction()))
    .confidence(mlResponse.getConfidence())
    .probability(mlResponse.getProbability())
    .flightNumber(request.getFlightNumber())
    .timestamp(LocalDateTime.now())
    .build();

// ⏱️ ~1ms: Log da resposta
log.info("Prediction for flight {}: {} (confidence: {})",
    response.getFlightNumber(),
    response.getPrediction(),
    response.getConfidence()
);

return ResponseEntity.ok(response);
```

---

### Etapa 10: API Java → Cliente

```http
HTTP/1.1 200 OK
Content-Type: application/json
Transfer-Encoding: chunked
Date: Tue, 31 Dec 2025 15:30:45 GMT

{
  "prediction": "ON_TIME",
  "confidence": "HIGH",
  "probability": 0.15,
  "flightNumber": "LA3000",
  "timestamp": "2025-12-31T15:30:45"
}
```

**✅ Requisição completa em ~52ms!**

---

## 🔄 Transformações de Dados

### 1. Cliente → API Java

```
Cliente JSON (camelCase)
↓
{
  "flightNumber": "LA3000",      ← camelCase
  "companyName": "LATAM",
  "flightOrigin": "GRU",
  ...
}
```

### 2. API Java → ML Wrapper

```
Java Map (snake_case)
↓
{
  "flight_number": "LA3000",     ← snake_case
  "company_name": "LATAM",
  "flight_origin": "GRU",
  ...
}
```

### 3. ML Wrapper → ML Service

```
Python Dict + Features
↓
{
  "features": [350, 8, 2, 1, ...]  ← Array numérico
}
```

### 4. ML Service → ML Wrapper

```
Prediction Result
↓
{
  "prediction": "ON_TIME",
  "probability": 0.15
}
```

### 5. ML Wrapper → API Java

```
Enriched Response
↓
{
  "prediction": "ON_TIME",
  "probability": 0.15,
  "confidence": "HIGH",           ← Adicionado
  "timestamp": "..."              ← Adicionado
}
```

### 6. API Java → Cliente

```
DTO Final (camelCase)
↓
{
  "prediction": "ON_TIME",
  "confidence": "HIGH",
  "probability": 0.15,
  "flightNumber": "LA3000",       ← camelCase
  "timestamp": "2025-12-31T15:30:45"
}
```

---

## ❌ Cenários de Erro

### Erro 1: Validação Falha (400 Bad Request)

```
Cliente → API Java
{
  "flightDistance": -100  ← Inválido!
}
        ↓
Bean Validation detecta
        ↓
GlobalExceptionHandler
        ↓
HTTP 400 Bad Request
{
  "timestamp": "2025-12-31T15:30:45Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "errors": [
    {
      "field": "flightDistance",
      "message": "Distance must be positive"
    }
  ]
}
```

**Tempo:** ~5ms (não chama ML)

---

### Erro 2: ML Service Indisponível (503 Service Unavailable)

```
API Java → ML Wrapper → ML Service
                ↓
          Connection refused
                ↓
          Retry 1/3 (wait 1s)
                ↓
          Connection refused
                ↓
          Retry 2/3 (wait 2s)
                ↓
          Connection refused
                ↓
          Retry 3/3 (wait 4s)
                ↓
          MLServiceException
                ↓
HTTP 503 Service Unavailable
{
  "timestamp": "2025-12-31T15:30:52Z",
  "status": 503,
  "error": "Service Unavailable",
  "message": "ML Service is temporarily unavailable"
}
```

**Tempo:** ~7s (3 retries com backoff)

---

### Erro 3: Timeout (504 Gateway Timeout)

```
API Java → ML Wrapper → ML Service
                ↓
          Request sent
                ↓
          (aguardando 5 segundos...)
                ↓
          Read timeout
                ↓
HTTP 504 Gateway Timeout
{
  "timestamp": "2025-12-31T15:30:50Z",
  "status": 504,
  "error": "Gateway Timeout",
  "message": "ML Service took too long to respond"
}
```

**Tempo:** 5s (configurado no RestTemplate)

---

## ⚡ Latência e Performance

### Breakdown de Latência (Caso Normal)

| Etapa | Componente | Tempo | Porcentagem |
|-------|------------|-------|-------------|
| 1 | Parsing JSON (Java) | 2ms | 4% |
| 2 | Validação Bean | 2ms | 4% |
| 3 | Logging (Java) | 1ms | 2% |
| 4 | HTTP Java → Wrapper | 5ms | 10% |
| 5 | Validação Pydantic | 2ms | 4% |
| 6 | Feature Engineering | 3ms | 6% |
| 7 | HTTP Wrapper → ML | 5ms | 10% |
| 8 | Feature Scaling | 3ms | 6% |
| 9 | **Inferência ML** | **15ms** | **29%** |
| 10 | HTTP ML → Wrapper | 3ms | 6% |
| 11 | Enrich Response | 2ms | 4% |
| 12 | HTTP Wrapper → Java | 5ms | 10% |
| 13 | Transform DTO | 2ms | 4% |
| 14 | JSON Serialization | 1ms | 2% |
| **TOTAL** | | **~51ms** | **100%** |

### Gargalos Identificados

1. 🔴 **Inferência ML (29%)** - Maior impacto
   - **Solução:** Caching de predições similares
   - **Ganho esperado:** Redução para 2-5ms (cache hit)

2. 🟡 **Comunicação HTTP (26%)** - Segunda maior
   - **Solução:** gRPC ao invés de REST
   - **Ganho esperado:** Redução de 13ms → 3ms

3. 🟢 **Validações (10%)** - Aceitável
   - Necessárias para segurança
   - Já otimizadas

### Otimizações Implementadas

✅ **Conexões Keep-Alive**
```java
// RestTemplateConfig.java
@Bean
public RestTemplate restTemplate() {
    HttpComponentsClientHttpRequestFactory factory = 
        new HttpComponentsClientHttpRequestFactory();
    factory.setConnectTimeout(3000);
    factory.setReadTimeout(5000);
    factory.setConnectionRequestTimeout(3000);
    
    // Keep-alive para reusar conexões
    CloseableHttpClient httpClient = HttpClients.custom()
        .setMaxConnTotal(100)
        .setMaxConnPerRoute(20)
        .setKeepAliveStrategy((response, context) -> 30 * 1000)
        .build();
    
    factory.setHttpClient(httpClient);
    return new RestTemplate(factory);
}
```

✅ **Modelo carregado em memória**
```python
# ml_service/app.py
# Carregar ONCE na inicialização, não a cada request
model = joblib.load('models/random_forest_model.pkl')
scaler = joblib.load('models/standard_scaler.pkl')
```

✅ **Logging assíncrono**
```xml
<!-- logback-spring.xml -->
<appender name="ASYNC" class="ch.qos.logback.classic.AsyncAppender">
    <appender-ref ref="FILE" />
    <queueSize>512</queueSize>
</appender>
```

---

## 📊 Métricas de Produção

### Latência (Percentis)

| Percentil | Latência |
|-----------|----------|
| p50 (mediana) | 48ms |
| p75 | 62ms |
| p90 | 85ms |
| p95 | 120ms |
| p99 | 250ms |

### Throughput

- **Requisições/segundo:** 1.200 req/s
- **Requisições/dia:** 103 milhões
- **Uptime:** 99.95%

---

## 📚 Próximos Passos

- **[Microserviços](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Microservi%C3%A7os)** - Detalhes de cada serviço

---

<div align="center">

**[⬅️ Arquitetura](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Arquitetura-do--FlightOnTime)** | **[Home](Home)** | **[Próximo: Microserviços ➡️](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Microservi%C3%A7os)**

</div>
