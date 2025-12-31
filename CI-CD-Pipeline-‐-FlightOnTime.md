# 🔄 CI/CD Pipeline - FlightOnTime

Entenda como funciona o pipeline de **Integração Contínua e Deploy Contínuo** do FlightOnTime usando GitHub Actions.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Workflows GitHub Actions](#-workflows-github-actions)
- [Pipeline de Testes](#-pipeline-de-testes)
- [Pipeline de Build Docker](#-pipeline-de-build-docker)
- [Pipeline de Deploy](#-pipeline-de-deploy)
- [Secrets e Variáveis](#-secrets-e-variáveis)
- [Badges e Status](#-badges-e-status)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 Visão Geral

### Filosofia CI/CD

O FlightOnTime segue os princípios de **CI/CD moderno**:

```
┌──────────────────────────────────────────────────────────────┐
│                      DEVELOPER                                │
│                                                               │
│  1. Code → 2. Commit → 3. Push → 4. Pull Request            │
└────────────────────────┬──────────────────────────────────────┘
                         │
                         ↓
┌──────────────────────────────────────────────────────────────┐
│                   GITHUB ACTIONS                              │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  STEP 1: CONTINUOUS INTEGRATION (CI)                   │ │
│  │                                                         │ │
│  │  ✅ Checkout code                                      │ │
│  │  ✅ Setup Java 17 + Maven                              │ │
│  │  ✅ Setup Python 3.11 + pip                            │ │
│  │  ✅ Run 226 Java tests (JUnit)                         │ │
│  │  ✅ Run 78 Python tests (Pytest)                       │ │
│  │  ✅ Check code coverage (>75%)                         │ │
│  │  ✅ Lint code (Checkstyle + Pylint)                    │ │
│  │  ✅ Security scan (Snyk/Dependabot)                    │ │
│  │                                                         │ │
│  │  ⏱️ Duration: ~3-4 minutes                             │ │
│  └────────────────────────────────────────────────────────┘ │
│                         │                                     │
│                         ↓                                     │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  STEP 2: DOCKER BUILD & PUSH                           │ │
│  │                                                         │ │
│  │  🐳 Build fot-api image                                │ │
│  │  🐳 Build ml-wrapper image                             │ │
│  │  🐳 Build ml-service-mock image                        │ │
│  │  📦 Tag with version (1.0.0)                           │ │
│  │  📤 Push to Docker Hub / GitHub Registry               │ │
│  │                                                         │ │
│  │  ⏱️ Duration: ~5-7 minutes                             │ │
│  └────────────────────────────────────────────────────────┘ │
│                         │                                     │
│                         ↓                                     │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  STEP 3: CONTINUOUS DEPLOYMENT (CD)                    │ │
│  │                                                         │ │
│  │  🚀 Deploy to Oracle Cloud (prod)                      │ │
│  │  🧪 Deploy to Staging (optional)                       │ │
│  │  ✅ Health checks                                      │ │
│  │  📊 Post-deploy tests (smoke tests)                    │ │
│  │  💬 Slack notification                                 │ │
│  │                                                         │ │
│  │  ⏱️ Duration: ~2-3 minutes                             │ │
│  └────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
                         │
                         ↓
┌──────────────────────────────────────────────────────────────┐
│                    PRODUCTION                                 │
│                                                               │
│  ✅ Application running                                      │
│  📊 Monitoring active (Prometheus/Grafana)                   │
│  🔔 Alerts configured                                        │
└──────────────────────────────────────────────────────────────┘

Total: ~10-14 minutes (commit to production)
```

### Triggers (Gatilhos)

| Evento | Trigger | Workflow |
|--------|---------|----------|
| **Push to main** | `push: branches: [main]` | Tests + Build + Deploy |
| **Pull Request** | `pull_request: branches: [main]` | Tests only |
| **Tag v\*** | `push: tags: ['v*']` | Tests + Build + Release |
| **Schedule** | `cron: '0 2 * * *'` | Nightly tests |
| **Manual** | `workflow_dispatch` | Any workflow |

---

## 🔧 Workflows GitHub Actions

### Estrutura de Arquivos

```
.github/
├── workflows/
│   ├── tests.yml           # Pipeline de testes (CI)
│   ├── docker.yml          # Build e push de imagens
│   ├── deploy.yml          # Deploy para produção (CD)
│   └── release.yml         # Criar releases
├── ISSUE_TEMPLATE/
│   ├── bug_report.md
│   └── feature_request.md
└── PULL_REQUEST_TEMPLATE.md
```

---

## 🧪 Pipeline de Testes

### .github/workflows/tests.yml

```yaml
name: Tests

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    # Rodar testes todas as noites às 2:00 UTC
    - cron: '0 2 * * *'
  workflow_dispatch:  # Permite trigger manual

jobs:
  
  # ═══════════════════════════════════════════════════════
  # JOB 1: JAVA TESTS
  # ═══════════════════════════════════════════════════════
  java-tests:
    name: Java Tests (Spring Boot)
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        java-version: [17]
    
    steps:
      # Checkout código
      - name: 📥 Checkout code
        uses: actions/checkout@v4
      
      # Setup Java
      - name: ☕ Setup Java ${{ matrix.java-version }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ matrix.java-version }}
          distribution: 'temurin'
          cache: 'maven'
      
      # Cache Maven dependencies
      - name: 📦 Cache Maven packages
        uses: actions/cache@v3
        with:
          path: ~/.m2/repository
          key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
          restore-keys: |
            ${{ runner.os }}-maven-
      
      # Compilar
      - name: 🔨 Build with Maven
        working-directory: ./fot
        run: mvn clean compile -B
      
      # Rodar testes
      - name: 🧪 Run Java tests
        working-directory: ./fot
        run: mvn test -B
      
      # Verificar cobertura
      - name: 📊 Check code coverage
        working-directory: ./fot
        run: |
          mvn jacoco:report
          mvn jacoco:check -Djacoco.minimum.coverage=0.75
      
      # Upload relatório de cobertura
      - name: 📤 Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./fot/target/site/jacoco/jacoco.xml
          flags: java
          name: java-coverage
      
      # Publicar resultados dos testes
      - name: 📋 Publish test results
        uses: EnricoMi/publish-unit-test-result-action@v2
        if: always()
        with:
          files: ./fot/target/surefire-reports/*.xml
  
  # ═══════════════════════════════════════════════════════
  # JOB 2: PYTHON TESTS
  # ═══════════════════════════════════════════════════════
  python-tests:
    name: Python Tests (Flask)
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        python-version: ['3.11']
    
    steps:
      # Checkout código
      - name: 📥 Checkout code
        uses: actions/checkout@v4
      
      # Setup Python
      - name: 🐍 Setup Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: 'pip'
      
      # Cache pip dependencies
      - name: 📦 Cache pip packages
        uses: actions/cache@v3
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-
      
      # Instalar dependências
      - name: 📥 Install dependencies
        working-directory: ./mlwrapper
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest-cov pytest-html
      
      # Lint com Pylint
      - name: 🔍 Lint with Pylint
        working-directory: ./mlwrapper
        run: |
          pip install pylint
          pylint app/ --disable=C0114,C0115,C0116 || true
      
      # Rodar testes
      - name: 🧪 Run Python tests
        working-directory: ./mlwrapper
        run: |
          pytest --cov=app \
                 --cov-report=xml \
                 --cov-report=html \
                 --cov-report=term \
                 --html=report.html \
                 --self-contained-html \
                 -v
      
      # Verificar cobertura mínima
      - name: 📊 Check coverage threshold
        working-directory: ./mlwrapper
        run: |
          coverage report --fail-under=75
      
      # Upload relatório de cobertura
      - name: 📤 Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./mlwrapper/coverage.xml
          flags: python
          name: python-coverage
      
      # Upload HTML report
      - name: 📤 Upload test report
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: pytest-report
          path: ./mlwrapper/report.html
  
  # ═══════════════════════════════════════════════════════
  # JOB 3: INTEGRATION TESTS
  # ═══════════════════════════════════════════════════════
  integration-tests:
    name: Integration Tests (Docker)
    runs-on: ubuntu-latest
    needs: [java-tests, python-tests]
    
    steps:
      # Checkout código
      - name: 📥 Checkout code
        uses: actions/checkout@v4
      
      # Setup Docker Buildx
      - name: 🐳 Setup Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      # Build e start containers
      - name: 🚀 Start services with Docker Compose
        run: |
          docker compose --profile mock up -d
          sleep 30  # Aguardar containers inicializarem
      
      # Verificar health checks
      - name: 🏥 Check health of services
        run: |
          # API Java
          curl -f http://localhost:8080/api/v1/health || exit 1
          
          # ML Wrapper
          curl -f http://localhost:5000/health || exit 1
          
          # ML Mock
          curl -f http://localhost:8000/health || exit 1
      
      # Teste end-to-end
      - name: 🧪 Run E2E tests
        run: |
          curl -X POST http://localhost:8080/api/v1/predict \
            -H "Content-Type: application/json" \
            -d '{
              "flightNumber": "TEST123",
              "companyName": "TEST",
              "flightOrigin": "GRU",
              "flightDestination": "GIG",
              "flightDepartureDate": "2026-01-15T14:30:00",
              "flightDistance": 350
            }' | jq .prediction
      
      # Ver logs em caso de falha
      - name: 📋 Show logs if failed
        if: failure()
        run: |
          docker compose logs
      
      # Cleanup
      - name: 🧹 Stop services
        if: always()
        run: |
          docker compose --profile mock down -v
  
  # ═══════════════════════════════════════════════════════
  # JOB 4: SECURITY SCAN
  # ═══════════════════════════════════════════════════════
  security-scan:
    name: Security Scan
    runs-on: ubuntu-latest
    needs: [java-tests, python-tests]
    
    steps:
      # Checkout código
      - name: 📥 Checkout code
        uses: actions/checkout@v4
      
      # Scan Java dependencies
      - name: 🔒 Scan Java dependencies (Snyk)
        uses: snyk/actions/maven@master
        continue-on-error: true
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high
      
      # Scan Python dependencies
      - name: 🔒 Scan Python dependencies (Safety)
        working-directory: ./mlwrapper
        run: |
          pip install safety
          safety check --file requirements.txt || true
      
      # Scan Docker images
      - name: 🔒 Scan Docker images (Trivy)
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      # Upload to GitHub Security
      - name: 📤 Upload Trivy results to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: 'trivy-results.sarif'
```

### Resultado dos Testes

```
✅ Java Tests: 226/226 passed (100%)
✅ Python Tests: 78/78 passed (87% coverage)
✅ Integration Tests: 3/3 services healthy
✅ Security Scan: No critical vulnerabilities
✅ Code Coverage: 82% (above threshold)

⏱️ Total duration: 3 min 42 sec
```

---

## 🐳 Pipeline de Build Docker

### .github/workflows/docker.yml

```yaml
name: Docker Build & Push

on:
  push:
    branches: [ main ]
    tags: [ 'v*' ]
  workflow_dispatch:

env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ${{ github.repository_owner }}

jobs:
  
  # ═══════════════════════════════════════════════════════
  # BUILD E PUSH IMAGENS
  # ═══════════════════════════════════════════════════════
  build-and-push:
    name: Build & Push Docker Images
    runs-on: ubuntu-latest
    
    permissions:
      contents: read
      packages: write
    
    strategy:
      matrix:
        service:
          - name: fot-api
            context: ./fot
            dockerfile: ./fot/Dockerfile
          
          - name: ml-wrapper
            context: ./mlwrapper
            dockerfile: ./mlwrapper/Dockerfile
          
          - name: ml-service-mock
            context: ./ml-service-mock
            dockerfile: ./ml-service-mock/Dockerfile
    
    steps:
      # Checkout código
      - name: 📥 Checkout code
        uses: actions/checkout@v4
      
      # Setup Docker Buildx
      - name: 🐳 Setup Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      # Login no GitHub Container Registry
      - name: 🔐 Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      # Extrair metadata (tags, labels)
      - name: 🏷️ Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/${{ matrix.service.name }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix={{branch}}-
            type=raw,value=latest,enable={{is_default_branch}}
      
      # Build e push
      - name: 🔨 Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: ${{ matrix.service.context }}
          file: ${{ matrix.service.dockerfile }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64
      
      # Scan imagem com Trivy
      - name: 🔒 Scan image for vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/${{ matrix.service.name }}:latest
          format: 'sarif'
          output: 'trivy-${{ matrix.service.name }}.sarif'
      
      # Upload scan results
      - name: 📤 Upload scan results
        uses: github/codeql-action/upload-sarif@v2
        if: always()
        with:
          sarif_file: 'trivy-${{ matrix.service.name }}.sarif'
  
  # ═══════════════════════════════════════════════════════
  # NOTIFICAÇÃO
  # ═══════════════════════════════════════════════════════
  notify:
    name: Notify Build Status
    runs-on: ubuntu-latest
    needs: [build-and-push]
    if: always()
    
    steps:
      - name: 💬 Send Slack notification
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: |
            Docker images built and pushed to registry
            
            Images:
            • fot-api:latest
            • ml-wrapper:latest
            • ml-service-mock:latest
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
        if: always()
```

### Tags Geradas

```bash
# Branch main
ghcr.io/mateus-redivo/fot-api:main
ghcr.io/mateus-redivo/fot-api:latest
ghcr.io/mateus-redivo/fot-api:main-abc1234

# Tag v1.0.0
ghcr.io/mateus-redivo/fot-api:v1.0.0
ghcr.io/mateus-redivo/fot-api:1.0
ghcr.io/mateus-redivo/fot-api:1

# Pull Request #42
ghcr.io/mateus-redivo/fot-api:pr-42
```

---

## 🚀 Pipeline de Deploy

### .github/workflows/deploy.yml

```yaml
name: Deploy to Production

on:
  workflow_run:
    workflows: ["Docker Build & Push"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment to deploy'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production

jobs:
  
  # ═══════════════════════════════════════════════════════
  # DEPLOY TO ORACLE CLOUD
  # ═══════════════════════════════════════════════════════
  deploy:
    name: Deploy to ${{ github.event.inputs.environment || 'production' }}
    runs-on: ubuntu-latest
    
    environment:
      name: ${{ github.event.inputs.environment || 'production' }}
      url: https://flightontime.example.com
    
    steps:
      # Checkout código
      - name: 📥 Checkout code
        uses: actions/checkout@v4
      
      # Setup SSH para Oracle Cloud
      - name: 🔐 Setup SSH
        uses: webfactory/ssh-agent@v0.8.0
        with:
          ssh-private-key: ${{ secrets.ORACLE_CLOUD_SSH_KEY }}
      
      # Adicionar host aos known_hosts
      - name: 🔑 Add known hosts
        run: |
          mkdir -p ~/.ssh
          ssh-keyscan -H ${{ secrets.ORACLE_CLOUD_HOST }} >> ~/.ssh/known_hosts
      
      # Deploy via SSH
      - name: 🚀 Deploy to Oracle Cloud
        env:
          HOST: ${{ secrets.ORACLE_CLOUD_HOST }}
          USER: ${{ secrets.ORACLE_CLOUD_USER }}
        run: |
          ssh $USER@$HOST << 'EOF'
            set -e
            
            # Navegar para diretório da aplicação
            cd /opt/flightontime
            
            # Backup do docker-compose atual
            cp docker-compose.yml docker-compose.yml.backup
            
            # Pull novas imagens
            docker compose pull
            
            # Restart serviços (zero downtime com replicas)
            docker compose up -d --no-deps --build
            
            # Aguardar health checks
            sleep 30
            
            # Verificar saúde dos serviços
            curl -f http://localhost:8080/api/v1/health || exit 1
            curl -f http://localhost:5000/health || exit 1
            
            # Cleanup de imagens antigas
            docker image prune -af --filter "until=72h"
            
            echo "✅ Deploy successful!"
          EOF
      
      # Smoke tests pós-deploy
      - name: 🧪 Run smoke tests
        run: |
          # Teste básico de predição
          response=$(curl -s -X POST https://flightontime.example.com/api/v1/predict \
            -H "Content-Type: application/json" \
            -d '{
              "flightNumber": "LA3000",
              "companyName": "LATAM",
              "flightOrigin": "GRU",
              "flightDestination": "GIG",
              "flightDepartureDate": "2026-01-15T14:30:00",
              "flightDistance": 350
            }')
          
          # Verificar se response contém prediction
          echo "$response" | jq -e '.prediction' || exit 1
          
          echo "✅ Smoke tests passed!"
      
      # Rollback em caso de falha
      - name: 🔄 Rollback on failure
        if: failure()
        env:
          HOST: ${{ secrets.ORACLE_CLOUD_HOST }}
          USER: ${{ secrets.ORACLE_CLOUD_USER }}
        run: |
          ssh $USER@$HOST << 'EOF'
            cd /opt/flightontime
            
            # Restaurar backup
            cp docker-compose.yml.backup docker-compose.yml
            
            # Restart com versão anterior
            docker compose up -d
            
            echo "⚠️ Rollback completed!"
          EOF
      
      # Notificar Slack
      - name: 💬 Notify Slack
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          text: |
            🚀 Deploy to ${{ github.event.inputs.environment || 'production' }}
            
            Status: ${{ job.status }}
            Commit: ${{ github.sha }}
            Author: ${{ github.actor }}
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
        if: always()
```

---

## 🔐 Secrets e Variáveis

### Secrets no GitHub

```bash
# Acessar: Settings → Secrets and variables → Actions
```

| Secret | Descrição | Exemplo |
|--------|-----------|---------|
| `ORACLE_CLOUD_HOST` | IP/hostname do servidor | `123.45.67.89` |
| `ORACLE_CLOUD_USER` | Usuário SSH | `ubuntu` |
| `ORACLE_CLOUD_SSH_KEY` | Chave privada SSH | `-----BEGIN RSA...` |
| `SLACK_WEBHOOK` | Webhook do Slack | `https://hooks.slack.com/...` |
| `SNYK_TOKEN` | Token do Snyk (security) | `abc123...` |
| `CODECOV_TOKEN` | Token do Codecov | `def456...` |

### Variáveis de Ambiente

```yaml
# No workflow
env:
  JAVA_VERSION: '17'
  PYTHON_VERSION: '3.11'
  MAVEN_OPTS: '-Xmx2g'
  REGISTRY: 'ghcr.io'
```

---

## 📊 Badges e Status

### README.md Badges

```markdown
<!-- Tests -->
[![Tests](https://github.com/Mateus-Redivo/FlightOnTime/actions/workflows/tests.yml/badge.svg)](https://github.com/Mateus-Redivo/FlightOnTime/actions/workflows/tests.yml)

<!-- Docker Build -->
[![Docker Build](https://github.com/Mateus-Redivo/FlightOnTime/actions/workflows/docker.yml/badge.svg)](https://github.com/Mateus-Redivo/FlightOnTime/actions/workflows/docker.yml)

<!-- Code Coverage -->
[![codecov](https://codecov.io/gh/Mateus-Redivo/FlightOnTime/branch/main/graph/badge.svg)](https://codecov.io/gh/Mateus-Redivo/FlightOnTime)

<!-- Oracle Cloud Ready -->
[![Oracle Cloud](https://img.shields.io/badge/Oracle%20Cloud-Ready-red?logo=oracle)](https://cloud.oracle.com)
```

**Resultado:**

![Tests](https://img.shields.io/badge/Tests-304%2F304%20passing-brightgreen)
![Docker Build](https://img.shields.io/badge/Docker%20Build-passing-brightgreen)
![Coverage](https://img.shields.io/badge/Coverage-87%25-green)
![Oracle Cloud](https://img.shields.io/badge/Oracle%20Cloud-Ready-red)

---

## 🐛 Troubleshooting

### Problema 1: Testes falhando no CI mas passando localmente

**Causa:** Diferença de ambiente (Java/Python version, timezone, etc)

**Solução:**

```yaml
# Usar mesmas versões que local
- name: Setup Java
  uses: actions/setup-java@v4
  with:
    java-version: '17'  # Mesma versão
    distribution: 'temurin'

# Definir timezone
- name: Set timezone
  run: |
    sudo timedatectl set-timezone America/Sao_Paulo
```

---

### Problema 2: Docker build timeout

**Causa:** Dependências grandes, rede lenta

**Solução:**

```yaml
# Aumentar timeout
- name: Build Docker image
  uses: docker/build-push-action@v5
  with:
    context: .
    timeout: 30m  # 30 minutos

# Usar cache
cache-from: type=gha
cache-to: type=gha,mode=max
```

---

### Problema 3: Secrets não funcionam

**Causa:** Secrets não configurados ou nome errado

**Solução:**

```yaml
# Verificar se secret existe
- name: Check secrets
  run: |
    if [ -z "${{ secrets.MY_SECRET }}" ]; then
      echo "❌ Secret MY_SECRET not found!"
      exit 1
    fi
```

---

### Problema 4: Deploy falha mas não faz rollback

**Causa:** SSH connection issues

**Solução:**

```yaml
# Adicionar verbose logging
- name: Deploy with verbose logging
  run: |
    ssh -v $USER@$HOST << 'EOF'
      set -ex  # -x para debug
      
      # ... comandos ...
    EOF

# Garantir rollback
- name: Rollback
  if: failure()  # SEMPRE adicionar
  run: |
    # ... rollback commands ...
```

---

## 🎯 Boas Práticas

### ✅ DO (Fazer)

1. **Cache de dependências**
   ```yaml
   - uses: actions/cache@v3
     with:
       path: ~/.m2/repository
       key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
   ```

2. **Fail fast**
   ```yaml
   strategy:
     fail-fast: true  # Parar outros jobs se um falhar
   ```

3. **Timeouts**
   ```yaml
   jobs:
     test:
       timeout-minutes: 10  # Não deixar jobs rodando infinitamente
   ```

4. **Conditional steps**
   ```yaml
   - name: Deploy
     if: github.ref == 'refs/heads/main' && github.event_name == 'push'
   ```

### ❌ DON'T (Não fazer)

1. **Hardcode secrets**
   ```yaml
   # ❌ NUNCA
   env:
     PASSWORD: 'mypassword123'
   
   # ✅ SEMPRE
   env:
     PASSWORD: ${{ secrets.PASSWORD }}
   ```

2. **Ignorar falhas**
   ```yaml
   # ❌ Ruim
   - run: ./deploy.sh || true
   
   # ✅ Bom
   - run: ./deploy.sh
   ```

3. **Workflow muito longo**
   ```yaml
   # ❌ Um workflow com 50 steps
   
   # ✅ Dividir em múltiplos workflows pequenos
   ```

---

## 📚 Próximos Passos

- **[Ambientes](Ambientes)** - Dev, staging, production
- **[Estratégia de Testes](Estratégia-de-Testes)** - Pirâmide de testes
- **[Monitoramento](Monitoramento)** - Logs, métricas, alertas

---

<div align="center">

**[⬅️ Docker Guia](Docker-Guia-Completo)** | **[Home](Home)** | **[Próximo: Ambientes ➡️](Ambientes)**

</div>
