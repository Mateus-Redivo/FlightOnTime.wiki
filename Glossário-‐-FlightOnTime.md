# 📖 Glossário - FlightOnTime

Definições de termos técnicos, siglas e conceitos usados no projeto FlightOnTime.

---

## 📋 Sumário

- [A-D](#a-d)
- [E-H](#e-h)
- [I-L](#i-l)
- [M-P](#m-p)
- [Q-T](#q-t)
- [U-Z](#u-z)

---

## A-D

### API (Application Programming Interface)
Interface de comunicação entre sistemas. O FlightOnTime expõe uma **API REST** em `/api/v1/predict` para receber requisições de predição.

**Exemplo:**
```http
POST /api/v1/predict
Content-Type: application/json
```

---

### Backoff Exponencial
Estratégia de retry que aumenta o tempo de espera exponencialmente entre tentativas.

**Exemplo:**
```
Tentativa 1: aguardar 1s
Tentativa 2: aguardar 2s
Tentativa 3: aguardar 4s
Tentativa 4: aguardar 8s
```

Usado no ML Wrapper para chamar o ML Service com resiliência.

---

### Bean Validation
Framework Java (JSR 303/380) para validar objetos usando annotations.

**Exemplo:**
```java
public class FlightPredictionRequestDTO {
    @NotBlank(message = "Flight number is required")
    @Pattern(regexp = "^[A-Z]{2}[0-9]{3,4}$")
    private String flightNumber;
}
```

---

### Bootstrap
Fase inicial de inicialização de uma aplicação. No Spring Boot, inclui:
- Carregamento de configurações
- Criação de beans
- Setup de dependências

---

### Bucket (S3/Cloud Storage)
Contêiner de armazenamento de objetos em nuvem. Potencial uso futuro para armazenar:
- Modelos ML treinados
- Datasets históricos
- Logs arquivados

---

### Build Multi-Stage
Técnica de Dockerfile que usa múltiplos estágios para reduzir tamanho da imagem.

**Exemplo:**
```dockerfile
# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Runtime
FROM eclipse-temurin:17-jre-alpine
COPY --from=builder /app/target/fot-0.0.1-SNAPSHOT.jar app.jar
CMD ["java", "-jar", "app.jar"]
```

**Benefício:** Redução de 800MB → 250MB na imagem final.

---

### Cache Hit/Miss
- **Cache Hit:** Dado encontrado no cache (rápido)
- **Cache Miss:** Dado não encontrado, precisa buscar na origem (lento)

**Exemplo no FlightOnTime:**
```
Request LA3000 GRU→CGH 2026-01-15
↓
Check Redis Cache
├─ HIT:  Return em 5ms ✅
└─ MISS: Call ML Service (50ms) → Store in cache
```

---

### CI/CD (Continuous Integration/Continuous Deployment)
Prática de automatizar testes e deploy.

**No FlightOnTime:**
- **CI:** GitHub Actions roda 304 testes a cada commit
- **CD:** Deploy automático para Oracle Cloud após merge na main

---

### Circuit Breaker
Padrão de design que previne cascata de falhas ao "abrir o circuito" após múltiplas falhas.

**Estados:**
```
CLOSED (normal) → Requisições passam
    ↓ (muitas falhas)
OPEN (bloqueado) → Retorna erro imediato
    ↓ (após timeout)
HALF-OPEN (teste) → Tenta 1 requisição
    ↓ (sucesso)
CLOSED (recuperado)
```

Implementado no ML Wrapper para proteger o ML Service.

---

### Container
Unidade isolada de software que empacota código + dependências. FlightOnTime usa Docker containers:
- `fot-api` (Java/Spring Boot)
- `ml-wrapper` (Flask)
- `ml-service-mock` (FastAPI)

---

### CORS (Cross-Origin Resource Sharing)
Mecanismo de segurança que controla requisições entre diferentes domínios.

**Configuração no Spring:**
```java
@CrossOrigin(origins = "http://localhost:3000")
@PostMapping("/predict")
public ResponseEntity<FlightPredictionResponseDTO> predict() {
    // ...
}
```

---

### Coverage (Cobertura de Código)
Porcentagem de código testado por testes automatizados.

**FlightOnTime:**
- Java: Em análise (JaCoCo)
- Python: 87% (Pytest-cov)
- Meta: >85% de cobertura

---

### Data Drift
Mudança nas características dos dados ao longo do tempo, afetando performance do modelo ML.

**Exemplo:**
```
Modelo treinado em 2024:
- Voos de GRU eram 70% pontuais

Dados de 2026:
- Voos de GRU são 50% pontuais
→ Modelo precisa ser retreinado!
```

---

### Deployment
Processo de colocar aplicação em produção. No FlightOnTime:
```
Code → Build → Test → Docker Image → Push Registry → Deploy Oracle Cloud
```

---

### DTO (Data Transfer Object)
Objeto que transporta dados entre camadas.

**Exemplo:**
```java
// Request DTO (entrada)
public class FlightPredictionRequestDTO {
    private String flightNumber;
    private String flightOrigin;
    // ...
}

// Response DTO (saída)
public class FlightPredictionResponseDTO {
    private FlightPrediction prediction;
    private String confidence;
    // ...
}
```

**Benefício:** Desacopla API externa do modelo interno.

---

## E-H

### Endpoint
URL que expõe uma funcionalidade da API.

**FlightOnTime Endpoints:**
```
POST   /api/v1/predict    - Predição de atraso
GET    /health            - Health check
GET    /swagger-ui.html   - Documentação
```

---

### Environment Variables (Variáveis de Ambiente)
Configurações externas à aplicação.

**Exemplo docker-compose.yml:**
```yaml
environment:
  - ML_SERVICE_URL=http://ml-service:8001
  - LOG_LEVEL=INFO
  - SPRING_PROFILES_ACTIVE=prod
```

---

### ETL (Extract, Transform, Load)
Processo de pipeline de dados:
1. **Extract:** Extrair dados de fontes (APIs, DBs)
2. **Transform:** Limpar, transformar, enriquecer
3. **Load:** Carregar em destino (Feature Store, DB)

**Futuro no FlightOnTime:**
```
FlightAware API → Extract → Transform (clean, validate) → Load (Feature Store)
```

---

### Exception Handler
Componente que captura e trata erros de forma centralizada.

**Exemplo:**
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationErrors() {
        // Retorna HTTP 400 com detalhes do erro
    }
}
```

---

### Feature (Feature Engineering)
Variável de entrada usada no modelo ML. FlightOnTime usa 15 features:

**Exemplos:**
- `flight_distance` (numérico)
- `hour_of_day` (0-23)
- `day_of_week` (0-6)
- `is_weekend` (booleano)
- `company_size` (categórico)

---

### Flask
Micro-framework Python para criar APIs web. Usado no **ML Wrapper** para fazer ponte entre Java e Python.

**Exemplo:**
```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/predict', methods=['POST'])
def predict():
    data = request.get_json()
    # ... processar
    return jsonify(result)
```

---

### Gunicorn
Servidor WSGI Python para produção. Roda o Flask no ML Wrapper.

**Configuração:**
```bash
gunicorn --bind 0.0.0.0:5000 \
         --workers 4 \
         --timeout 30 \
         app:app
```

---

### Health Check
Endpoint que verifica se serviço está funcionando.

**Exemplo:**
```bash
$ curl http://localhost:5000/health
{
  "status": "healthy",
  "timestamp": "2025-12-31T15:30:00Z",
  "uptime_seconds": 86400
}
```

---

### HPA (Horizontal Pod Autoscaler)
Recurso do Kubernetes que escala pods automaticamente baseado em métricas.

**Exemplo (futuro):**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fot-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fot-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

## I-L

### IATA Code
Código de 3 letras para aeroportos/companhias.

**Exemplos:**
- **GRU** - Aeroporto de Guarulhos (São Paulo)
- **CGH** - Aeroporto de Congonhas (São Paulo)
- **GIG** - Aeroporto do Galeão (Rio de Janeiro)
- **LA** - LATAM Airlines

---

### Idempotência
Propriedade de uma operação que produz o mesmo resultado se executada múltiplas vezes.

**Exemplo:**
```
Request 1: POST /predict → Result: "DELAYED"
Request 2: POST /predict (mesmos dados) → Result: "DELAYED" (igual)
```

No FlightOnTime, predições são **idempotentes** (mesma entrada = mesma saída).

---

### Inference (Inferência)
Processo de usar modelo treinado para fazer predições.

**No ML Service:**
```python
# Carregar modelo
model = joblib.load('random_forest_model.pkl')

# Inference
features = [350, 8, 2, 1, 0, 0, 1, 1, 0.07, 3]
prediction = model.predict([features])  # ON_TIME ou DELAYED
```

**Latência:** ~15ms (maior gargalo do sistema)

---

### Integration Test (Teste de Integração)
Teste que verifica comunicação entre componentes.

**Exemplo FlightOnTime:**
```bash
# Subir todos os containers
docker compose up -d

# Testar fluxo completo: Client → API Java → ML Wrapper → ML Mock
curl -X POST http://localhost:8080/api/v1/predict \
  -d '{"flightNumber": "LA3000", ...}'

# Verificar resposta completa
```

---

### JaCoCo (Java Code Coverage)
Ferramenta para medir cobertura de testes em Java.

**Uso:**
```bash
mvn clean test
mvn jacoco:report

# Relatório em: target/site/jacoco/index.html
```

---

### JWT (JSON Web Token)
Token de autenticação baseado em JSON. Futuro uso no FlightOnTime:

**Exemplo:**
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIn0.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Estrutura:**
- Header (algoritmo)
- Payload (dados do usuário)
- Signature (verificação)

---

### Kafka
Plataforma de streaming de dados. Planejada para FlightOnTime v2.0:

```
External APIs → Kafka Topics → Consumers → Feature Store
```

**Tópicos planejados:**
- `flight-updates` - Status de voos
- `weather-data` - Dados meteorológicos
- `predictions` - Predições realizadas

---

### Latency (Latência)
Tempo entre requisição e resposta.

**FlightOnTime Latency Breakdown:**
```
Total: 51ms
├─ API Java: 10ms (20%)
├─ ML Wrapper: 11ms (22%)
└─ ML Service: 30ms (58%)
```

**Percentis:**
- p50: 48ms
- p95: 120ms
- p99: 250ms

---

### Load Balancer
Distribui tráfego entre múltiplas instâncias.

**Futuro com Kubernetes:**
```
Client → Load Balancer → [Pod 1, Pod 2, Pod 3]
```

---

## M-P

### Maven
Ferramenta de build para Java. Usa `pom.xml` para gerenciar dependências.

**Comandos úteis:**
```bash
mvn clean compile    # Compilar
mvn test            # Rodar testes
mvn package         # Gerar JAR
mvn clean install   # Build completo
```

---

### Microserviço
Arquitetura onde aplicação é dividida em serviços pequenos e independentes.

**FlightOnTime Microserviços:**
```
1. fot-api (8080)        - API REST em Java
2. ml-wrapper (5000)     - Integração Python
3. ml-service (8001)     - Modelo ML
```

**Vantagens:**
- Deploy independente
- Escalabilidade granular
- Tecnologias diferentes por serviço

---

### Mock
Simulação de um componente para testes.

**ML Service Mock:**
```python
@app.route('/predict', methods=['POST'])
def predict():
    # Não usa modelo real, apenas retorna valor fixo
    return jsonify({
        "prediction": "DELAYED",
        "probability": 0.75
    })
```

Usado em desenvolvimento quando modelo real não está disponível.

---

### Model Training (Treinamento de Modelo)
Processo de ensinar modelo ML com dados históricos.

**Pipeline:**
```
Dados históricos → Feature Engineering → Split (train/test) 
    → Treinar modelo → Validar → Salvar modelo
```

**Frameworks:**
- scikit-learn (atual)
- TensorFlow (futuro)

---

### MTTR (Mean Time To Recover)
Tempo médio para recuperar serviço após falha.

**Meta FlightOnTime:**
- Atual: ~30 minutos
- Meta 2026: <5 minutos

---

### ORM (Object-Relational Mapping)
Técnica que mapeia objetos para tabelas de banco de dados. Futuro uso no FlightOnTime:

**Exemplo com JPA:**
```java
@Entity
@Table(name = "predictions")
public class Prediction {
    @Id
    @GeneratedValue
    private Long id;
    
    private String flightNumber;
    private LocalDateTime timestamp;
    private String prediction;
}
```

---

### Observability (Observabilidade)
Capacidade de entender estado interno do sistema através de:
1. **Logs** - Eventos textuais
2. **Metrics** - Números (latência, CPU, etc)
3. **Traces** - Fluxo de requisições

**Stack planejada:**
- Logs: ELK Stack
- Metrics: Prometheus/Grafana
- Traces: Jaeger

---

### p50/p95/p99 (Percentis)
Métricas estatísticas de performance:

- **p50 (mediana):** 50% das requisições são mais rápidas
- **p95:** 95% das requisições são mais rápidas
- **p99:** 99% das requisições são mais rápidas

**Exemplo FlightOnTime:**
```
p50: 48ms   - Típica requisição
p95: 120ms  - Requisição lenta
p99: 250ms  - Pior caso
```

---

### Pod (Kubernetes)
Menor unidade deployável no K8s. Contém 1+ containers.

**Exemplo (futuro):**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fot-api-pod
spec:
  containers:
  - name: fot-api
    image: ghcr.io/mateus-redivo/fot-api:latest
    ports:
    - containerPort: 8080
```

---

### Prometheus
Sistema de monitoramento e alerta. Coleta métricas via HTTP.

**Exemplo de métrica:**
```
# HELP api_requests_total Total de requisições
# TYPE api_requests_total counter
api_requests_total{method="POST",endpoint="/predict"} 1523
```

---

### Pydantic
Biblioteca Python para validação de dados usando type hints.

**Exemplo no ML Wrapper:**
```python
from pydantic import BaseModel, Field

class PredictionRequest(BaseModel):
    flight_number: str = Field(..., min_length=5, max_length=7)
    flight_distance: int = Field(..., gt=0)
    
    @validator('flight_number')
    def validate_format(cls, v):
        if not v[:2].isalpha():
            raise ValueError('Invalid format')
        return v
```

---

## Q-T

### Query Parameter
Parâmetro passado na URL após `?`.

**Exemplo:**
```http
GET /api/v1/flights?origin=GRU&destination=CGH&date=2026-01-15
                    ↑ query parameters
```

---

### Rate Limiting
Limitar número de requisições por período.

**Exemplo (futuro):**
```
Free tier: 100 requests/hora
Pro tier:  10.000 requests/hora
```

**Implementação:**
```java
@RateLimiter(name = "predictAPI", fallbackMethod = "rateLimitFallback")
public ResponseEntity<FlightPredictionResponseDTO> predict() {
    // ...
}
```

---

### Redis
Banco de dados in-memory ultra-rápido. Planejado para cache no FlightOnTime:

**Uso:**
```python
import redis

cache = redis.Redis(host='localhost', port=6379)

# Set com TTL de 1 hora
cache.setex('prediction:LA3000', 3600, json.dumps(result))

# Get
cached = cache.get('prediction:LA3000')
```

---

### Resilience (Resiliência)
Capacidade de continuar funcionando mesmo com falhas parciais.

**Técnicas no FlightOnTime:**
- Retry com backoff
- Circuit breaker
- Timeouts
- Fallbacks
- Health checks

---

### REST (Representational State Transfer)
Estilo arquitetural para APIs. FlightOnTime usa REST:

**Princípios:**
- Stateless (sem estado)
- HTTP verbs (POST, GET, PUT, DELETE)
- JSON como formato de dados
- URLs descritivas

---

### Rollback
Reverter deploy para versão anterior após falha.

**Exemplo:**
```bash
# Deploy falhou
docker compose up -d  # v1.1.0 ❌

# Rollback
cp docker-compose.yml.backup docker-compose.yml
docker compose up -d  # v1.0.0 ✅
```

---

### Saga Pattern
Padrão para transações distribuídas em microserviços. Futuro uso quando houver múltiplas operações:

**Exemplo:**
```
1. Criar predição → Sucesso
2. Salvar no DB → Sucesso
3. Enviar notificação → Falha
   ↓ Compensação
   Reverter etapas 1 e 2
```

---

### Smoke Test
Teste básico após deploy para verificar funcionamento.

**Exemplo:**
```bash
# Deploy concluído, rodar smoke test
curl -f https://api.flightontime.com/health || exit 1
curl -X POST https://api.flightontime.com/api/v1/predict \
  -d '{"flightNumber": "LA3000", ...}' || exit 1

echo "✅ Smoke tests passed!"
```

---

### Spring Boot
Framework Java para criar aplicações. Base do **fot-api**.

**Features usadas:**
- Spring Web (REST API)
- Spring Validation (Bean Validation)
- Spring Boot Actuator (Health checks)
- SpringDoc OpenAPI (Swagger)

---

### Swagger/OpenAPI
Especificação para documentar APIs REST.

**Acesso no FlightOnTime:**
```
http://localhost:8080/swagger-ui.html
```

**Gerado automaticamente** a partir das annotations Java.

---

### Throughput
Número de requisições processadas por segundo.

**FlightOnTime:**
- Atual: 1.200 req/s
- Meta 2026: 10.000 req/s (com cache)

---

### Timeout
Tempo máximo de espera por resposta.

**Configuração:**
```java
@Configuration
public class RestTemplateConfig {
    @Bean
    public RestTemplate restTemplate() {
        HttpComponentsClientHttpRequestFactory factory = 
            new HttpComponentsClientHttpRequestFactory();
        factory.setConnectTimeout(3000);  // 3s para conectar
        factory.setReadTimeout(5000);     // 5s para ler resposta
        return new RestTemplate(factory);
    }
}
```

---

### TTL (Time To Live)
Tempo de vida de um dado (usado em cache).

**Exemplo:**
```python
# Cache por 1 hora
cache.setex('key', ttl=3600, value=data)
```

**Estratégias no FlightOnTime:**
- Predições: 1 hora
- Dados de voo: 24 horas
- Dados de aeroporto: 7 dias

---

## U-Z

### Unit Test (Teste Unitário)
Teste isolado de uma única unidade de código.

**Exemplo:**
```java
@Test
void testValidFlightNumber() {
    FlightPredictionRequestDTO dto = new FlightPredictionRequestDTO();
    dto.setFlightNumber("LA3000");
    
    Set<ConstraintViolation<FlightPredictionRequestDTO>> violations = 
        validator.validate(dto);
    
    assertTrue(violations.isEmpty());
}
```

**FlightOnTime:**
- Java: 226 testes
- Python: 78 testes
- Total: 304 testes

---

### Uptime
Porcentagem de tempo que sistema está disponível.

**Cálculo:**
```
Uptime = (Total time - Downtime) / Total time × 100

Exemplo:
- 30 dias (720 horas)
- Downtime: 20 minutos (0.33 horas)
- Uptime: (720 - 0.33) / 720 × 100 = 99.95%
```

**Meta FlightOnTime:** 99.99% (43 minutos de downtime/ano)

---

### Validation
Verificação de dados de entrada.

**Tipos no FlightOnTime:**
1. **Sintática:** Formato correto (regex, tamanho)
2. **Semântica:** Valores válidos (distância > 0)
3. **Negócio:** Regras de domínio (origem ≠ destino)

---

### Volume (Docker)
Armazenamento persistente para containers.

**Exemplo docker-compose.yml:**
```yaml
volumes:
  postgres-data:    # Dados do PostgreSQL
  redis-data:       # Dados do Redis
  ml-models:        # Modelos ML

services:
  postgres:
    volumes:
      - postgres-data:/var/lib/postgresql/data
```

---

### Webhook
Callback HTTP que notifica eventos.

**Exemplo (futuro):**
```json
POST https://customer.com/webhook/flight-alerts
{
  "event": "prediction_changed",
  "flight": "LA3000",
  "prediction": "DELAYED"
}
```

---

### YAML (YAML Ain't Markup Language)
Formato de configuração legível.

**Usado em:**
- `docker-compose.yml` - Orquestração
- `.github/workflows/*.yml` - CI/CD
- Kubernetes manifests (futuro)

---

### Zero Downtime Deployment
Deploy sem interrupção de serviço.

**Estratégias:**
1. **Blue-Green:** 2 ambientes (blue=atual, green=novo)
2. **Rolling Update:** Substituir instâncias gradualmente
3. **Canary:** Deploy para 10% dos usuários primeiro

**FlightOnTime usa:** Rolling update com Docker Compose

```bash
docker compose up -d --no-deps --scale fot-api=3
```

---

## 🔍 Glossário por Categoria

### Arquitetura
- Microserviço
- API
- REST
- DTO
- Circuit Breaker
- Load Balancer

### DevOps
- Docker/Container
- CI/CD
- Kubernetes/Pod
- Deployment
- Rollback
- Health Check

### Machine Learning
- Inference
- Feature
- Model Training
- Data Drift
- Mock

### Performance
- Latency
- Throughput
- Cache Hit/Miss
- p50/p95/p99
- TTL

### Testes
- Unit Test
- Integration Test
- Smoke Test
- Coverage
- Mock

### Segurança
- JWT
- CORS
- Rate Limiting
- Validation

---

## 📚 Próximos Passos

- **[Roadmap](Roadmap)** - Futuro do projeto
- **[Arquitetura do Sistema](Arquitetura-do-Sistema)** - Visão técnica
- **[FAQ](FAQ)** - Perguntas frequentes

---

<div align="center">

**[⬅️ Roadmap](Roadmap)** | **[Home](Home)**

---

**✨ Glossário atualizado em: 31 de Dezembro de 2025**

*Tem algum termo que deveria estar aqui? [Abra uma issue](https://github.com/Mateus-Redivo/FlightOnTime/issues)!*

</div>
