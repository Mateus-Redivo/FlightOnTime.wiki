# 📦 Guia de Instalação - FlightOnTime

Este guia detalha como instalar e configurar o FlightOnTime em diferentes ambientes.

---

## 📋 Sumário

- [Pré-requisitos](#-pré-requisitos)
- [Instalação com Docker](#-instalação-com-docker-recomendado)
- [Instalação Manual (Sem Docker)](#-instalação-manual-sem-docker)
- [Instalação para Desenvolvimento](#-instalação-para-desenvolvimento)
- [Configuração Avançada](#-configuração-avançada)
- [Verificação da Instalação](#-verificação-da-instalação)
- [Troubleshooting](#-troubleshooting)

---

## 🔧 Pré-requisitos

### Opção 1: Com Docker (Recomendado)

| Software | Versão Mínima | Verificar | Download |
|----------|---------------|-----------|----------|
| **Docker** | 20.10+ | `docker --version` | [docker.com](https://docker.com) |
| **Docker Compose** | 2.0+ | `docker compose version` | (incluído no Docker Desktop) |
| **Git** | 2.30+ | `git --version` | [git-scm.com](https://git-scm.com) |

**Recursos de Hardware:**

- 💾 **RAM**: 4GB mínimo (8GB recomendado)
- 💿 **Disco**: 5GB livres
- 🖥️ **CPU**: 2 cores mínimo (4 cores recomendado)

---

### Opção 2: Sem Docker (Desenvolvimento)

| Software | Versão | Verificar |
|----------|--------|-----------|
| **Java JDK** | 17 LTS | `java --version` |
| **Maven** | 3.8+ | `mvn --version` |
| **Python** | 3.11+ | `python --version` |
| **pip** | 23.0+ | `pip --version` |

**Recursos de Hardware:**

- 💾 **RAM**: 8GB mínimo (16GB recomendado)
- 💿 **Disco**: 10GB livres
- 🖥️ **CPU**: 4 cores mínimo

---

## 🐳 Instalação com Docker (Recomendado)

### Passo 1: Instalar Docker

#### Linux (Ubuntu/Debian)

```bash
# Remover versões antigas
sudo apt-get remove docker docker-engine docker.io containerd runc

# Instalar dependências
sudo apt-get update
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Adicionar chave GPG oficial
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Adicionar repositório
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalar Docker
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Adicionar usuário ao grupo docker (evita sudo)
sudo usermod -aG docker $USER
newgrp docker

# Verificar instalação
docker --version
docker compose version
```

#### MacOS

```bash
# Opção 1: Docker Desktop (GUI)
# Download: https://desktop.docker.com/mac/main/amd64/Docker.dmg

# Opção 2: Homebrew (CLI)
brew install --cask docker
```

#### Windows

1. Download [Docker Desktop para Windows](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)
2. Execute o instalador
3. Reinicie o computador
4. Abra Docker Desktop
5. Verifique: `docker --version` no PowerShell

---

### Passo 2: Clonar o Repositório

```bash
# Clone via HTTPS
git clone https://github.com/Mateus-Redivo/FlightOnTime.git
cd FlightOnTime

# Ou via SSH (se tiver chave configurada)
git clone git@github.com:Mateus-Redivo/FlightOnTime.git
cd FlightOnTime
```

**Estrutura esperada:**

```
FlightOnTime/
├── docker-compose.yml
├── fot/                  # API Java
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
├── mlwrapper/            # Python Flask
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app/
└── ml-service-mock/      # Mock ML
    ├── Dockerfile
    └── app.py
```

---

### Passo 3: Iniciar com Docker Compose

#### Modo Mock (Para Testes e Demos)

```bash
# Iniciar todos os serviços com ML mockado
docker compose --profile mock up -d

# Verificar status
docker compose ps

# Ver logs
docker compose logs -f
```

**Serviços iniciados:**

| Serviço | Porta | URL |
|---------|-------|-----|
| fot-api | 8080 | http://localhost:8080 |
| ml-wrapper | 5000 | http://localhost:5000 |
| ml-service-mock | 8000 | http://localhost:8000 |

#### Modo Produção (Com ML Real)

```bash
# Substituir ml-service-mock por serviço ML real
docker compose --profile production up -d
```

⚠️ **Nota**: Modo produção requer modelo ML treinado em `modelos-ml/model.pkl`

---

### Passo 4: Aguardar Inicialização

```bash
# Monitorar health checks
watch -n 2 'docker compose ps --format "table {{.Name}}\t{{.Status}}"'
```

**Tempo esperado:**

- ☕ fot-api: ~20-30 segundos
- 🐍 ml-wrapper: ~10-15 segundos
- 🤖 ml-service-mock: ~5-10 segundos

**Status esperado:**

```
NAME                  STATUS
fot-api               Up 30 seconds (healthy)
ml-wrapper            Up 25 seconds (healthy)
ml-service-mock       Up 20 seconds (healthy)
```

---

## 🔨 Instalação Manual (Sem Docker)

### Passo 1: Instalar Java 17

#### Linux (Ubuntu/Debian)

```bash
# Instalar OpenJDK 17
sudo apt update
sudo apt install openjdk-17-jdk

# Configurar JAVA_HOME
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Verificar
java --version
```

#### MacOS

```bash
# Homebrew
brew install openjdk@17

# Configurar PATH
echo 'export PATH="/usr/local/opt/openjdk@17/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

#### Windows

1. Download [OpenJDK 17](https://adoptium.net/temurin/releases/?version=17)
2. Instalar e adicionar ao PATH
3. Configurar `JAVA_HOME`

---

### Passo 2: Instalar Maven

```bash
# Linux/MacOS
wget https://dlcdn.apache.org/maven/maven-3/3.9.6/binaries/apache-maven-3.9.6-bin.tar.gz
tar xzvf apache-maven-3.9.6-bin.tar.gz
sudo mv apache-maven-3.9.6 /opt/maven

# Configurar PATH
echo 'export M2_HOME=/opt/maven' >> ~/.bashrc
echo 'export PATH=$M2_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Verificar
mvn --version
```

---

### Passo 3: Instalar Python 3.11+

#### Linux (Ubuntu 22.04+)

```bash
sudo apt update
sudo apt install python3.11 python3.11-venv python3.11-dev python3-pip

# Definir Python 3.11 como padrão
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.11 1
```

#### MacOS

```bash
brew install python@3.11

# Criar alias
echo 'alias python=/usr/local/bin/python3.11' >> ~/.zshrc
source ~/.zshrc
```

---

### Passo 4: Clonar e Configurar

```bash
# Clone
git clone https://github.com/Mateus-Redivo/FlightOnTime.git
cd FlightOnTime

# Criar ambiente virtual Python
cd mlwrapper
python -m venv venv
source venv/bin/activate  # Linux/MacOS
# venv\Scripts\activate   # Windows

# Instalar dependências Python
pip install --upgrade pip
pip install -r requirements.txt

# Voltar para raiz
cd ..
```

---

### Passo 5: Buildar API Java

```bash
cd fot

# Limpar e compilar
mvn clean install -DskipTests

# Ou com testes
mvn clean install

# Verificar JAR gerado
ls -lh target/fot-*.jar
```

---

### Passo 6: Iniciar Serviços Manualmente

#### Terminal 1: ML Service Mock

```bash
cd ml-service-mock
python app.py

# Aguarde: * Running on http://127.0.0.1:8000
```

#### Terminal 2: ML Wrapper

```bash
cd mlwrapper
source venv/bin/activate
python app/main.py

# Aguarde: * Running on http://127.0.0.1:5000
```

#### Terminal 3: API Java

```bash
cd fot
java -jar target/fot-0.0.1-SNAPSHOT.jar

# Aguarde: Started FotApplication in X.XXX seconds
```

---

## 💻 Instalação para Desenvolvimento

### Passo 1: IDEs Recomendadas

#### Para Java (fot-api)

- **IntelliJ IDEA** (Recomendado): [Download](https://www.jetbrains.com/idea/download/)
- **VS Code** com extensões:
  - Extension Pack for Java
  - Spring Boot Extension Pack
  - Lombok Annotators

#### Para Python (mlwrapper)

- **PyCharm** (Recomendado): [Download](https://www.jetbrains.com/pycharm/download/)
- **VS Code** com extensões:
  - Python
  - Pylance
  - Pylint
  - Black Formatter

---

### Passo 2: Configurar Hot Reload

#### Java (Spring Boot DevTools)

```xml
<!-- Adicionar em fot/pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

```bash
# Executar em modo dev
mvn spring-boot:run
```

#### Python (Flask Debug Mode)

```bash
# mlwrapper/app/main.py
if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

```bash
# Executar em modo dev
export FLASK_ENV=development
python app/main.py
```

---

### Passo 3: Configurar Testes

#### Testes Java

```bash
cd fot

# Rodar todos os testes
mvn test

# Rodar classe específica
mvn test -Dtest=FotApplicationTests

# Rodar com cobertura
mvn test jacoco:report
```

#### Testes Python

```bash
cd mlwrapper

# Rodar todos os testes
pytest

# Com cobertura
pytest --cov=app --cov-report=html --cov-report=term

# Ver relatório HTML
open htmlcov/index.html  # MacOS
xdg-open htmlcov/index.html  # Linux
```

---

## ⚙️ Configuração Avançada

### Variáveis de Ambiente

Crie arquivo `.env` na raiz:

```bash
# .env

# API Java
SERVER_PORT=8080
ML_WRAPPER_URL=http://ml-wrapper:5000

# ML Wrapper
FLASK_ENV=production
ML_SERVICE_URL=http://ml-service:8001
REQUEST_TIMEOUT=5
MAX_RETRIES=3

# Logging
LOG_LEVEL=INFO
```

**Carregar no Docker Compose:**

```yaml
services:
  fot-api:
    env_file:
      - .env
```

---

### Configuração de Recursos

#### Limitar Memória Docker

```yaml
services:
  fot-api:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M
```

#### Otimizar JVM

```bash
# fot/Dockerfile
ENV JAVA_OPTS="-Xms512m -Xmx2g -XX:+UseG1GC"
```

---

### Configuração de Rede

#### Adicionar Hostname Personalizado

```yaml
services:
  fot-api:
    networks:
      fot-network:
        aliases:
          - api.flightontime.local
```

#### Expor Portas Diferentes

```yaml
services:
  fot-api:
    ports:
      - "9090:8080"  # host:container
```

---

## ✅ Verificação da Instalação

### Health Checks

```bash
# API Java
curl http://localhost:8080/api/v1/health

# ML Wrapper
curl http://localhost:5000/health

# ML Service Mock
curl http://localhost:8000/predict
```

### Teste End-to-End

```bash
curl -X POST http://localhost:8080/api/v1/predict \
  -H "Content-Type: application/json" \
  -d '{
    "flightNumber": "TEST123",
    "companyName": "TEST",
    "flightOrigin": "GRU",
    "flightDestination": "GIG",
    "flightDepartureDate": "2026-01-15T14:30:00",
    "flightDistance": 350
  }'
```

**Resposta esperada (200 OK):**

```json
{
  "prediction": "ON_TIME",
  "confidence": "HIGH",
  "probability": 0.85,
  "flightNumber": "TEST123",
  "timestamp": "2025-12-30T20:45:00Z"
}
```

---

## 🐛 Troubleshooting

### Problema: Docker build falha com "out of memory"

**Solução:**

```bash
# Aumentar memória do Docker Desktop
# Settings → Resources → Memory → 4GB ou mais

# Ou buildar em etapas
docker build --memory="4g" --cpus="2" -t fot-api ./fot
```

---

### Problema: Port already in use

**Solução:**

```bash
# Linux/MacOS
sudo lsof -i :8080
kill -9 <PID>

# Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F

# Ou use portas diferentes
docker compose --profile mock up -d
# Editar docker-compose.yml: "9090:8080"
```

---

### Problema: Java 17 não encontrado

**Solução:**

```bash
# Verificar instalação
java --version

# Se não aparecer 17:
# Linux
sudo update-alternatives --config java

# MacOS
brew link openjdk@17 --force

# Verificar JAVA_HOME
echo $JAVA_HOME
```

---

### Problema: Python venv não ativa

**Solução:**

```bash
# Recriar venv
rm -rf venv
python3.11 -m venv venv

# Ativar (Linux/MacOS)
source venv/bin/activate

# Ativar (Windows PowerShell)
venv\Scripts\Activate.ps1

# Verificar
which python  # Deve apontar para venv/bin/python
```

---

### Problema: Maven build falha com "package does not exist"

**Solução:**

```bash
# Limpar cache do Maven
mvn clean
rm -rf ~/.m2/repository

# Rebuildar
mvn clean install -U  # -U força update de dependências
```

---

### Problema: Docker Compose retorna "network not found"

**Solução:**

```bash
# Remover networks antigas
docker network prune -f

# Recriar
docker compose --profile mock down
docker compose --profile mock up -d
```

---

## 📚 Próximos Passos

Instalação concluída com sucesso! Agora explore:

- **[Quick Start](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Quick-Start-%E2%80%90-FlightOnTime)** - Fazer primeira predição
- **[Arquitetura do Sistema](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Arquitetura-do--FlightOnTime)** - Entender o design

---

<div align="center">

**[⬅️ Quick Start](Quick-Start)** | **[Home](Home)** | **[Próximo: Arquitetura ➡️](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Arquitetura-do--FlightOnTime)**

</div>
