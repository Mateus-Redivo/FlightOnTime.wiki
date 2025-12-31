# 🐳 Docker Guia Completo - FlightOnTime

Guia completo de Docker para o FlightOnTime: desde conceitos básicos até deployment.

---

## 📋 Sumário

- [Conceitos Básicos](#-conceitos-básicos)
- [Dockerfiles](#-dockerfiles)
- [Docker Compose](#-docker-compose)
- [Redes e Volumes](#-redes-e-volumes)
- [Comandos Úteis](#-comandos-úteis)
- [Troubleshooting](#-troubleshooting)
- [Otimizações](#-otimizações)
- [Produção](#-produção)

---

## 📚 Conceitos Básicos

### O que é Docker?

Docker é uma plataforma de **containerização** que permite empacotar aplicações com todas suas dependências em containers isolados.

```
┌─────────────────────────────────────────────────┐
│               HOST MACHINE (Linux/Mac/Win)      │
│                                                 │
│  ┌──────────────────────────────────────────┐ │
│  │           DOCKER ENGINE                   │ │
│  │                                           │ │
│  │  ┌──────────┐  ┌──────────┐  ┌────────┐ │ │
│  │  │Container │  │Container │  │Container│ │ │
│  │  │  API     │  │ Wrapper  │  │   ML   │ │ │
│  │  │  Java 17 │  │Python3.11│  │Python  │ │ │
│  │  └──────────┘  └──────────┘  └────────┘ │ │
│  │                                           │ │
│  │  ┌───────────────────────────────────┐   │ │
│  │  │    fot-network (bridge)           │   │ │
│  │  └───────────────────────────────────┘   │ │
│  └──────────────────────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

### Vantagens do Docker

✅ **Isolamento**: Cada container é independente
✅ **Portabilidade**: "Funciona na minha máquina" = funciona em produção
✅ **Consistência**: Mesmo ambiente em dev, test e prod
✅ **Eficiência**: Compartilha kernel do host (mais leve que VMs)
✅ **Escalabilidade**: Fácil criar múltiplas réplicas
✅ **Versionamento**: Imagens imutáveis com tags

### Conceitos Chave

| Conceito | Descrição | Exemplo |
|----------|-----------|---------|
| **Image** | Template imutável | `fot-api:1.0.0` |
| **Container** | Instância rodando | `fot-api-container` |
| **Dockerfile** | Receita para criar image | `FROM java:17...` |
| **Volume** | Armazenamento persistente | `postgres-data:/var/lib/postgresql` |
| **Network** | Rede virtual entre containers | `fot-network` |
| **Compose** | Orquestração multi-container | `docker-compose.yml` |

---

## 📄 Dockerfiles

### Dockerfile: API Java (fot-api)

```dockerfile
# ═══════════════════════════════════════════════
# STAGE 1: BUILD
# ═══════════════════════════════════════════════
FROM maven:3.9-eclipse-temurin-17 AS build

# Configurar diretório de trabalho
WORKDIR /app

# Copiar apenas pom.xml primeiro (cache de dependências)
COPY pom.xml .

# Baixar dependências (layer cacheável)
RUN mvn dependency:go-offline -B

# Copiar código fonte
COPY src ./src

# Compilar e empacotar (skip tests para build mais rápido)
RUN mvn clean package -DskipTests

# ═══════════════════════════════════════════════
# STAGE 2: RUNTIME
# ═══════════════════════════════════════════════
FROM eclipse-temurin:17-jre-alpine

# Metadata
LABEL maintainer="flightontime@example.com"
LABEL version="1.0.0"
LABEL description="FlightOnTime API - Spring Boot"

# Instalar dependências do sistema
RUN apk add --no-cache curl wget

# Criar usuário não-root
RUN addgroup -g 1000 appuser && \
    adduser -D -u 1000 -G appuser appuser

# Configurar diretório de trabalho
WORKDIR /app

# Copiar JAR do stage de build
COPY --from=build /app/target/fot-*.jar app.jar

# Mudar ownership
RUN chown -R appuser:appuser /app

# Mudar para usuário não-root
USER appuser

# Configurar JVM (heap, GC)
ENV JAVA_OPTS="-Xms512m -Xmx2g -XX:+UseG1GC -XX:MaxGCPauseMillis=200"

# Expor porta
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s \
            --timeout=3s \
            --start-period=40s \
            --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/actuator/health || exit 1

# Executar aplicação
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

**Explicação das otimizações:**

1. **Multi-stage build**: Reduz imagem final de ~800MB → 250MB
2. **Layer caching**: `pom.xml` copiado antes do código
3. **Alpine Linux**: Base mínima (~5MB vs ~200MB)
4. **Non-root user**: Segurança (UID 1000)
5. **JVM tuning**: G1GC para baixa latência
6. **Health check**: Docker verifica saúde automaticamente

---

### Dockerfile: ML Wrapper (Flask)

```dockerfile
# ═══════════════════════════════════════════════
# BASE: Python 3.11 Slim
# ═══════════════════════════════════════════════
FROM python:3.11-slim

# Metadata
LABEL maintainer="flightontime@example.com"
LABEL version="1.0.0"
LABEL description="FlightOnTime ML Wrapper - Flask"

# Configurar diretório de trabalho
WORKDIR /app

# Instalar dependências do sistema
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl \
        gcc \
        python3-dev && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Copiar requirements.txt
COPY requirements.txt .

# Instalar dependências Python
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# Copiar código
COPY app/ ./app/

# Criar usuário não-root
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app

USER appuser

# Expor porta
EXPOSE 5000

# Health check
HEALTHCHECK --interval=30s \
            --timeout=3s \
            --start-period=10s \
            --retries=3 \
  CMD python -c "import requests; requests.get('http://localhost:5000/health', timeout=2)" || exit 1

# Executar com Gunicorn (4 workers)
CMD ["gunicorn", \
     "--bind", "0.0.0.0:5000", \
     "--workers", "4", \
     "--worker-class", "sync", \
     "--timeout", "30", \
     "--access-logfile", "-", \
     "--error-logfile", "-", \
     "app.main:app"]
```

**Workers Gunicorn:**
- 1 worker = ~80MB RAM
- 4 workers = ~320MB RAM
- Fórmula: `workers = (2 x CPU cores) + 1`

---

### Dockerfile: ML Service Mock

```dockerfile
# ═══════════════════════════════════════════════
# BASE: Python 3.11 Alpine (minimal)
# ═══════════════════════════════════════════════
FROM python:3.11-alpine

# Metadata
LABEL maintainer="flightontime@example.com"
LABEL version="1.0.0"
LABEL description="FlightOnTime ML Service Mock"

WORKDIR /app

# Instalar Flask (única dependência)
RUN pip install --no-cache-dir flask

# Copiar app
COPY app.py .

# Expor porta
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s \
            --timeout=3s \
            --start-period=5s \
            --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8000/health || exit 1

# Executar
CMD ["python", "app.py"]
```

**Por que Alpine?**
- Mock service é simples (só Flask)
- Alpine: 5MB base vs 126MB (python:3.11-slim)
- Imagem final: ~50MB vs ~200MB

---

## 🎼 Docker Compose

### docker-compose.yml Completo

```yaml
version: '3.8'

# ═══════════════════════════════════════════════
# NETWORKS
# ═══════════════════════════════════════════════
networks:
  fot-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16

# ═══════════════════════════════════════════════
# VOLUMES
# ═══════════════════════════════════════════════
volumes:
  maven-cache:  # Cache de dependências Maven
  pip-cache:    # Cache de dependências Python

# ═══════════════════════════════════════════════
# SERVICES
# ═══════════════════════════════════════════════
services:
  
  # ───────────────────────────────────────────
  # API JAVA (Spring Boot)
  # ───────────────────────────────────────────
  fot-api:
    build:
      context: ./fot
      dockerfile: Dockerfile
    image: fot-api:1.0.0
    container_name: fot-api
    hostname: fot-api
    
    ports:
      - "8080:8080"
    
    environment:
      # Spring
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILE:-prod}
      
      # ML Wrapper
      ML_WRAPPER_URL: http://ml-wrapper:5000
      ML_WRAPPER_TIMEOUT: 5000
      
      # Logging
      LOGGING_LEVEL_ROOT: INFO
      LOGGING_LEVEL_COM_BACKEND_FOT: DEBUG
      
      # JVM
      JAVA_OPTS: >
        -Xms512m
        -Xmx2g
        -XX:+UseG1GC
        -XX:MaxGCPauseMillis=200
        -XX:+HeapDumpOnOutOfMemoryError
        -XX:HeapDumpPath=/tmp/heap_dump.hprof
    
    volumes:
      - maven-cache:/root/.m2
      - ./logs/api:/app/logs
    
    networks:
      - fot-network
    
    depends_on:
      ml-wrapper:
        condition: service_healthy
    
    restart: unless-stopped
    
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M
    
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 3s
      start_period: 40s
      retries: 3
    
    labels:
      - "com.flightontime.service=api"
      - "com.flightontime.version=1.0.0"
  
  # ───────────────────────────────────────────
  # ML WRAPPER (Flask)
  # ───────────────────────────────────────────
  ml-wrapper:
    build:
      context: ./mlwrapper
      dockerfile: Dockerfile
    image: ml-wrapper:1.0.0
    container_name: ml-wrapper
    hostname: ml-wrapper
    
    ports:
      - "5000:5000"
    
    environment:
      # Flask
      FLASK_ENV: ${FLASK_ENV:-production}
      
      # ML Service
      ML_SERVICE_URL: http://ml-service-mock:8000
      ML_REQUEST_TIMEOUT: 5
      MAX_RETRIES: 3
      
      # Circuit Breaker
      CB_THRESHOLD: 5
      CB_TIMEOUT: 60
      
      # Logging
      LOG_LEVEL: INFO
      PYTHONUNBUFFERED: 1
    
    volumes:
      - pip-cache:/root/.cache/pip
      - ./logs/wrapper:/app/logs
    
    networks:
      - fot-network
    
    depends_on:
      ml-service-mock:
        condition: service_healthy
    
    restart: unless-stopped
    
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          cpus: '0.25'
          memory: 256M
    
    healthcheck:
      test: ["CMD", "python", "-c", "import requests; requests.get('http://localhost:5000/health', timeout=2)"]
      interval: 30s
      timeout: 3s
      start_period: 10s
      retries: 3
    
    labels:
      - "com.flightontime.service=ml-wrapper"
      - "com.flightontime.version=1.0.0"
  
  # ───────────────────────────────────────────
  # ML SERVICE MOCK
  # ───────────────────────────────────────────
  ml-service-mock:
    build:
      context: ./ml-service-mock
      dockerfile: Dockerfile
    image: ml-service-mock:1.0.0
    container_name: ml-service-mock
    hostname: ml-service-mock
    profiles:
      - mock  # Só roda com --profile mock
    
    ports:
      - "8000:8000"
    
    networks:
      - fot-network
    
    restart: unless-stopped
    
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 256M
    
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8000/health"]
      interval: 30s
      timeout: 3s
      start_period: 5s
      retries: 3
    
    labels:
      - "com.flightontime.service=ml-mock"
      - "com.flightontime.version=1.0.0"
  
  # ───────────────────────────────────────────
  # ML SERVICE (PRODUÇÃO - OPCIONAL)
  # ───────────────────────────────────────────
  ml-service:
    build:
      context: ./modelos-ml
      dockerfile: Dockerfile
    image: ml-service:1.0.0
    container_name: ml-service
    hostname: ml-service
    profiles:
      - production  # Só roda com --profile production
    
    ports:
      - "8001:8001"
    
    volumes:
      - ./modelos-ml/models:/app/models:ro  # Read-only
    
    networks:
      - fot-network
    
    restart: unless-stopped
    
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '1.0'
          memory: 512M
    
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8001/health"]
      interval: 30s
      timeout: 5s
      start_period: 30s
      retries: 3
    
    labels:
      - "com.flightontime.service=ml-prod"
      - "com.flightontime.version=1.0.0"
```

### Profiles

```bash
# Modo mock (desenvolvimento/testes)
docker compose --profile mock up -d

# Modo produção (ML real)
docker compose --profile production up -d

# Ambos (não recomendado)
docker compose --profile mock --profile production up -d
```

---

## 🌐 Redes e Volumes

### Rede Bridge (fot-network)

```bash
# Inspecionar rede
docker network inspect fot-network

# Resultado
{
  "Name": "fot-network",
  "Driver": "bridge",
  "Subnet": "172.20.0.0/16",
  "Gateway": "172.20.0.1",
  "Containers": {
    "fot-api": {
      "IPv4Address": "172.20.0.2/16"
    },
    "ml-wrapper": {
      "IPv4Address": "172.20.0.3/16"
    },
    "ml-service-mock": {
      "IPv4Address": "172.20.0.4/16"
    }
  }
}
```

**DNS automático:**
- `fot-api` → `172.20.0.2`
- `ml-wrapper` → `172.20.0.3`
- `ml-service-mock` → `172.20.0.4`

### Volumes

```bash
# Listar volumes
docker volume ls

# Inspecionar volume
docker volume inspect fot_maven-cache

# Limpar volumes não utilizados
docker volume prune
```

---

## 🛠️ Comandos Úteis

### Build

```bash
# Build todas as imagens
docker compose build

# Build sem cache (força rebuild)
docker compose build --no-cache

# Build serviço específico
docker compose build fot-api

# Build com progresso detalhado
docker compose build --progress=plain
```

### Up / Down

```bash
# Iniciar todos (foreground)
docker compose --profile mock up

# Iniciar todos (background - daemon)
docker compose --profile mock up -d

# Iniciar serviço específico
docker compose up -d fot-api

# Parar todos
docker compose down

# Parar e remover volumes
docker compose down -v

# Parar e remover imagens
docker compose down --rmi all
```

### Logs

```bash
# Todos os logs
docker compose logs

# Logs em tempo real (follow)
docker compose logs -f

# Logs de serviço específico
docker compose logs -f fot-api

# Últimas 100 linhas
docker compose logs --tail=100 ml-wrapper

# Logs desde timestamp
docker compose logs --since 2025-12-31T16:00:00
```

### Exec (Entrar no Container)

```bash
# Shell interativo no fot-api
docker compose exec fot-api sh

# Bash (se disponível)
docker compose exec fot-api bash

# Executar comando único
docker compose exec fot-api ls -la /app

# Como root
docker compose exec --user root fot-api apk add curl
```

### Status

```bash
# Status dos containers
docker compose ps

# Status formatado
docker compose ps --format "table {{.Name}}\t{{.Status}}\t{{.Ports}}"

# Ver recursos (CPU/RAM)
docker stats

# Ver processos
docker compose top
```

### Restart

```bash
# Reiniciar todos
docker compose restart

# Reiniciar serviço específico
docker compose restart ml-wrapper

# Parar serviço
docker compose stop fot-api

# Iniciar serviço parado
docker compose start fot-api
```

---

## 🐛 Troubleshooting

### Problema 1: Container não inicia

```bash
# Ver logs de erro
docker compose logs fot-api

# Ver eventos do Docker
docker events --since 1h

# Inspecionar container
docker inspect fot-api

# Verificar health check
docker inspect fot-api | grep -A 10 Health
```

### Problema 2: Conexão entre containers falha

```bash
# Testar DNS
docker compose exec fot-api ping ml-wrapper

# Testar conectividade HTTP
docker compose exec fot-api wget -O- http://ml-wrapper:5000/health

# Ver rede
docker network inspect fot-network
```

### Problema 3: Build falha com "out of memory"

```bash
# Aumentar memória do Docker Desktop
# Settings → Resources → Memory → 8GB

# Ou buildar com limite
docker compose build --memory 4g
```

### Problema 4: Port already in use

```bash
# Encontrar processo usando porta
sudo lsof -i :8080

# Matar processo
kill -9 <PID>

# Ou usar porta diferente no docker-compose.yml
# ports:
#   - "9090:8080"
```

### Problema 5: Volume permissions

```bash
# Entrar como root
docker compose exec --user root ml-wrapper sh

# Corrigir ownership
chown -R appuser:appuser /app

# Ou no Dockerfile
RUN chown -R 1000:1000 /app
```

---

## ⚡ Otimizações

### 1. Layer Caching

**❌ Ruim:**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .  # Copia tudo - invalida cache sempre
RUN pip install -r requirements.txt
```

**✅ Bom:**

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .  # Copia apenas requirements primeiro
RUN pip install -r requirements.txt  # Layer cacheável
COPY . .  # Copia código depois
```

### 2. Multi-stage Builds

**Antes:** 800MB (com Maven + JDK)
**Depois:** 250MB (apenas JRE + JAR)

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build
# ... build aqui ...

FROM eclipse-temurin:17-jre-alpine  # Apenas runtime
COPY --from=build /app/target/*.jar app.jar
```

### 3. .dockerignore

```
# .dockerignore
.git
.gitignore
node_modules
target
*.log
*.md
.env
.vscode
.idea
```

### 4.Healthchecks

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
  interval: 30s     # Verifica a cada 30s
  timeout: 3s       # Falha se demorar >3s
  start_period: 40s # Aguarda 40s antes de verificar
  retries: 3        # 3 falhas = unhealthy
```

### 5. Resource Limits

```yaml
deploy:
  resources:
    limits:
      cpus: '2.0'      # Máximo 2 cores
      memory: 2G       # Máximo 2GB
    reservations:
      cpus: '0.5'      # Reserva 0.5 core
      memory: 512M     # Reserva 512MB
```

---

## 🚀 Produção

### Boas Práticas

✅ **Usar usuários não-root**

```dockerfile
RUN useradd -m -u 1000 appuser
USER appuser
```

✅ **Imagens Alpine ou Slim**

```dockerfile
FROM python:3.11-alpine  # 5MB base
# vs
FROM python:3.11         # 1GB base
```

✅ **Health checks obrigatórios**

✅ **Logs para stdout/stderr**

```python
# ❌ Não gravar em arquivo
logging.basicConfig(filename='app.log')

# ✅ Gravar em stdout
logging.basicConfig(stream=sys.stdout)
```

✅ **Secrets via environment ou Docker secrets**

```bash
# ❌ Nunca no Dockerfile
ENV PASSWORD=secret123

# ✅ Via environment
docker run -e PASSWORD=$PASSWORD ...

# ✅ Ou Docker secrets
docker secret create db_password ./password.txt
```

✅ **Restart policies**

```yaml
restart: unless-stopped  # Produção
# ou
restart: on-failure:3    # Tenta 3 vezes
```

### Docker Compose para Produção

```yaml
version: '3.8'

services:
  fot-api:
    image: registry.example.com/fot-api:1.0.0  # Registry privado
    restart: unless-stopped
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    deploy:
      replicas: 3  # 3 réplicas
      update_config:
        parallelism: 1
        delay: 10s
      rollback_config:
        parallelism: 1
      resources:
        limits:
          cpus: '2'
          memory: 2G
```

### Monitoring

```yaml
# Prometheus + Grafana
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
  
  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
```

---

## 📚 Próximos Passos

- **[CI/CD Pipeline](https://github.com/Mateus-Redivo/FlightOnTime/wiki/CI-CD-Pipeline-%E2%80%90-FlightOnTime)** - GitHub Actions com Docker


---

<div align="center">

**[⬅️ Microserviços](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Microservi%C3%A7os)** | **[Home](Home)** | **[Próximo: CI/CD ➡️](https://github.com/Mateus-Redivo/FlightOnTime/wiki/CI-CD-Pipeline-%E2%80%90-FlightOnTime)**

</div>
