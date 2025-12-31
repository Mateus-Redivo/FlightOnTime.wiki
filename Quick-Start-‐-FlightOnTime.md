# 🚀 Quick Start - FlightOnTime

Comece a usar o FlightOnTime em **5 minutos**! Este guia rápido assume que você já tem Docker instalado.

---

## ⚡ Setup em 5 Minutos

### Passo 1: Clone o Repositório

```bash
git clone https://github.com/Mateus-Redivo/FlightOnTime.git
cd FlightOnTime
```

### Passo 2: Inicie com Docker

```bash
# Iniciar todos os serviços (modo mock - sem ML real)
docker compose --profile mock up -d

# Aguarde ~30 segundos para os containers inicializarem
```

### Passo 3: Verifique a Saúde

```bash
# Verificar API Java
curl http://localhost:8080/api/v1/health

# Verificar ML Wrapper
curl http://localhost:5000/health

# Verificar Mock ML Service
curl http://localhost:8000/predict
```

**Respostas esperadas:**

```json
// API Java (8080)
{
  "status": "UP",
  "checks": [...]
}

// ML Wrapper (5000)
{
  "status": "healthy",
  "ml_service_available": true
}

// Mock ML (8000)
{
  "prediction": "ON_TIME",
  "probability": 0.85
}
```

### Passo 4: Faça sua Primeira Predição

```bash
curl -X POST http://localhost:8080/api/v1/predict \
  -H "Content-Type: application/json" \
  -d '{
    "flightNumber": "AA1234",
    "companyName": "AA",
    "flightOrigin": "GRU",
    "flightDestination": "GIG",
    "flightDepartureDate": "2026-01-15T14:30:00",
    "flightDistance": 350
  }'
```

**Resposta:**

```json
{
  "prediction": "ON_TIME",
  "confidence": "HIGH",
  "probability": 0.92,
  "flightNumber": "AA1234",
  "timestamp": "2025-12-30T20:15:43Z"
}
```

🎉 **Pronto!** Você acabou de fazer sua primeira predição de voo!

---

## 📱 Interface Visual (Swagger)

Acesse a documentação interativa:

```
http://localhost:8080/swagger-ui.html
```

![Swagger UI Screenshot](https://img.shields.io/badge/Swagger-UI-85EA2D?logo=swagger)

Você pode testar todos os endpoints diretamente no navegador!

---

## 🎯 Exemplos Práticos

### Exemplo 1: Voo Doméstico Curto

```bash
# GRU → CGH (350 km)
curl -X POST http://localhost:8080/api/v1/predict \
  -H "Content-Type: application/json" \
  -d '{
    "flightNumber": "LA3000",
    "companyName": "LATAM",
    "flightOrigin": "GRU",
    "flightDestination": "CGH",
    "flightDepartureDate": "2026-02-10T08:00:00",
    "flightDistance": 350
  }'
```

**Resultado típico**: `ON_TIME` (voos curtos têm menos atrasos)

---

### Exemplo 2: Voo Internacional Longo

```bash
# GRU → EZE (2000 km)
curl -X POST http://localhost:8080/api/v1/predict \
  -H "Content-Type: application/json" \
  -d '{
    "flightNumber": "AR1234",
    "companyName": "Aerolíneas",
    "flightOrigin": "GRU",
    "flightDestination": "EZE",
    "flightDepartureDate": "2026-03-20T23:59:00",
    "flightDepartureTime": "23:59:00",
    "flightDistance": 2000
  }'
```

**Resultado típico**: Maior probabilidade de `DELAYED` (voos noturnos + longa distância)

---

### Exemplo 3: Testando Validações

```bash
# ❌ Erro: distância negativa
curl -X POST http://localhost:8080/api/v1/predict \
  -H "Content-Type: application/json" \
  -d '{
    "flightNumber": "XX9999",
    "companyName": "Test",
    "flightOrigin": "GRU",
    "flightDestination": "GIG",
    "flightDepartureDate": "2026-01-15T14:30:00",
    "flightDistance": -100
  }'
```

**Resposta (400 Bad Request):**

```json
{
  "timestamp": "2025-12-30T20:20:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "errors": [
    {
      "field": "flightDistance",
      "message": "A distância do voo deve ser maior que zero"
    }
  ]
}
```

---

## 🛑 Parar os Serviços

```bash
# Parar e remover containers
docker compose --profile mock down

# Parar e remover volumes (limpar tudo)
docker compose --profile mock down -v
```

---

## 🐛 Troubleshooting Rápido

### Problema: "Port 8080 already in use"

```bash
# Identificar processo usando a porta
sudo lsof -i :8080

# Matar o processo
kill -9 <PID>

# Ou usar outra porta
docker compose --profile mock up -d
# E editar docker-compose.yml para mapear 8081:8080
```

---

### Problema: "Container unhealthy"

```bash
# Ver logs do container problemático
docker compose logs fot-api
docker compose logs ml-wrapper
docker compose logs ml-service-mock

# Reiniciar serviço específico
docker compose restart fot-api
```

---

### Problema: "Connection refused"

```bash
# Verificar se os containers estão rodando
docker compose ps

# Ver status de saúde
docker compose ps --format "table {{.Name}}\t{{.Status}}\t{{.Ports}}"

# Aguardar health checks (pode levar 30-60s)
watch -n 2 'docker compose ps'
```

---

## 📊 Monitoramento Rápido

### Ver Logs em Tempo Real

```bash
# Todos os serviços
docker compose logs -f

# Serviço específico
docker compose logs -f fot-api
docker compose logs -f ml-wrapper

# Últimas 100 linhas
docker compose logs --tail=100 fot-api
```

### Verificar Recursos (CPU/Memória)

```bash
# Stats ao vivo
docker stats

# Formatado
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
```

---

## 🎓 Próximos Passos

Agora que você já rodou o projeto, explore mais:

### Para Desenvolvedores

1. **[Guia de Instalação](Guia-de-Instalação)** - Setup completo do ambiente de desenvolvimento
2. **[Arquitetura do Sistema](Arquitetura-do-Sistema)** - Entenda como tudo funciona
3. **[Configurando Ambiente Local](Configurando-Ambiente-Local)** - Rodar sem Docker

### Para Usuários da API

1. **[Endpoints REST](Endpoints-REST)** - Documentação completa da API
2. **[Modelos de Dados](Modelos-de-Dados)** - DTOs e schemas
3. **[Códigos de Erro](Códigos-de-Erro)** - Tratamento de erros

### Para DevOps

1. **[Docker Guia Completo](Docker-Guia-Completo)** - Docker em produção
2. **[CI/CD Pipeline](CI-CD-Pipeline)** - GitHub Actions
3. **[Deploy Oracle Cloud](Deploy-Oracle-Cloud)** - Deploy em produção

---

## 💡 Dicas Úteis

### Atalhos de Docker Compose

```bash
# Alias úteis para adicionar no ~/.bashrc ou ~/.zshrc
alias dcup='docker compose --profile mock up -d'
alias dcdown='docker compose --profile mock down'
alias dclogs='docker compose logs -f'
alias dcps='docker compose ps'
alias dcrestart='docker compose restart'
```

### Testando Performance

```bash
# Instalar Apache Bench (se não tiver)
sudo apt-get install apache2-utils  # Ubuntu/Debian
brew install ab                      # MacOS

# Teste de carga (100 requisições, 10 concorrentes)
ab -n 100 -c 10 \
   -p request.json \
   -T application/json \
   http://localhost:8080/api/v1/predict
```

**Arquivo `request.json`:**

```json
{
  "flightNumber": "AA1234",
  "companyName": "AA",
  "flightOrigin": "GRU",
  "flightDestination": "GIG",
  "flightDepartureDate": "2026-01-15T14:30:00",
  "flightDistance": 350
}
```

---

## 📞 Precisa de Ajuda?

- 📖 **Documentação**: [Wiki Completa](Home)
- 🐛 **Bugs**: [Reportar Issue](https://github.com/Mateus-Redivo/FlightOnTime/issues/new?template=bug_report.md)
- 💬 **Dúvidas**: [GitHub Discussions](https://github.com/Mateus-Redivo/FlightOnTime/discussions)
- 📧 **Contato**: Criar issue no GitHub

---

<div align="center">

**[⬅️ Introdução ao Projeto](Introdução-ao-Projeto)** | **[Home](Home)** | **[Próximo: Guia de Instalação ➡️](Guia-de-Instalação)**

</div>
