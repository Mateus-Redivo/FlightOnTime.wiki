# 🏠 Wiki FlightOnTime - Início

Bem-vindo à documentação completa do **FlightOnTime**, um sistema inteligente de previsão de atrasos de voos usando Machine Learning!

---

## 📚 Índice da Wiki

### 🎯 Primeiros Passos
- **[Introdução ao Projeto](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Introdu%C3%A7%C3%A3o-ao-Projeto-FlightOnTime)** - O que é, objetivos e visão geral
- **[Quick Start](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Quick-Start-%E2%80%90-FlightOnTime)** - Começar em 5 minutos
- **[Guia de Instalação](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Guia-de-Instala%C3%A7%C3%A3o-%E2%80%90-FlightOnTime)** - Instalação detalhada passo a passo

### 🏗️ Arquitetura e Design
- **[Arquitetura do Sistema](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Arquitetura-do--FlightOnTime)** - Visão geral da arquitetura
- **[Fluxo de Dados](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Fluxo-de-Dados)** - Como os dados fluem pelo sistema
- **[Microserviços](https://github.com/Mateus-Redivo/FlightOnTime/wiki/Microservi%C3%A7os)** - Detalhamento de cada serviço
- **[Comunicação entre Serviços](Comunicação-entre-Serviços)** - Protocolos e APIs

### 💻 Componentes Técnicos
- **[API Java (Spring Boot)](API-Java-Spring-Boot)** - Backend principal
- **[ML Wrapper (Flask)](ML-Wrapper-Flask)** - Camada de integração Python
- **[Serviço ML](Serviço-ML)** - Modelo de Machine Learning
- **[Banco de Dados](Banco-de-Dados)** - Estrutura e modelagem

### 🐳 Docker & DevOps
- **[Docker Guia Completo](Docker-Guia-Completo)** - Containers e orquestração
- **[CI/CD Pipeline](CICD-Pipeline)** - Automação e deploy
- **[Ambientes](Ambientes)** - Dev, staging e produção

### 🧪 Testes e Qualidade
- **[Estratégia de Testes](Estratégia-de-Testes)** - Visão geral dos testes
- **[Testes Java](Testes-Java)** - 226 testes unitários
- **[Testes Python](Testes-Python)** - 78 testes unitários
- **[Testes de Integração](Testes-de-Integração)** - E2E testing

### 📊 Machine Learning
- **[Pipeline ML](Pipeline-ML)** - Coleta, limpeza e treinamento
- **[Modelos Utilizados](Modelos-Utilizados)** - Random Forest, CatBoost
- **[Feature Engineering](Feature-Engineering)** - Engenharia de features
- **[Métricas e Avaliação](Métricas-e-Avaliação)** - Performance do modelo

### 🔧 Desenvolvimento
- **[Configurando Ambiente Local](Configurando-Ambiente-Local)** - Setup desenvolvimento
- **[Convenções de Código](Convenções-de-Código)** - Padrões e estilo
- **[Contribuindo](Contribuindo)** - Como contribuir
- **[Troubleshooting](Troubleshooting)** - Problemas comuns

### 📖 Referência da API
- **[Endpoints REST](Endpoints-REST)** - Documentação completa da API
- **[Modelos de Dados](Modelos-de-Dados)** - DTOs e schemas
- **[Códigos de Erro](Códigos-de-Erro)** - Tratamento de erros
- **[Autenticação](Autenticação)** - Segurança e tokens

### 🚀 Deploy e Produção
- **[Deploy Oracle Cloud](Deploy-Oracle-Cloud)** - Guia de deploy
- **[Monitoramento](Monitoramento)** - Logs e métricas
- **[Backup e Recovery](Backup-e-Recovery)** - Estratégias de backup
- **[Performance](Performance)** - Otimizações

### 📝 Recursos Adicionais
- **[FAQ](FAQ)** - Perguntas frequentes
- **[Glossário](Glossário)** - Termos técnicos
- **[Roadmap](Roadmap)** - Próximas features
- **[Changelog](Changelog)** - Histórico de mudanças

---

## 🎯 Sobre o Projeto

### O que é FlightOnTime?

FlightOnTime é um **sistema completo de previsão de atrasos de voos** que combina:

- ✈️ **API REST robusta** (Java Spring Boot)
- 🤖 **Machine Learning** (Python/Flask)  
- 🐳 **Arquitetura de Microserviços** (Docker)
- ✅ **304 testes automatizados**
- 📊 **87% de cobertura de código**

### Casos de Uso

1. **Companhias Aéreas**: Otimizar operações e reduzir custos
2. **Aeroportos**: Melhorar gestão de pátios e gates
3. **Passageiros**: Planejar viagens com mais segurança
4. **Agências**: Oferecer informações em tempo real

### Principais Funcionalidades

- 🔮 Predição de atrasos com confiança (LOW/MEDIUM/HIGH)
- 📊 Probabilidade numérica (0-100%)
- ⚡ Resposta em milissegundos
- 🔒 Validação robusta de dados
- 🐳 Fácil deploy com Docker
- 📈 Health checks e monitoramento

---

## 🚀 Quick Links

### Para Desenvolvedores
- 💻 [Configurar Ambiente](Configurando-Ambiente-Local)
- 🐛 [Reportar Bug](https://github.com/Mateus-Redivo/FlightOnTime/issues/new?template=bug_report.md)
- ✨ [Solicitar Feature](https://github.com/Mateus-Redivo/FlightOnTime/issues/new?template=feature_request.md)

### Para Usuários
- 📖 [Documentação da API](Endpoints-REST)
- 🧪 [Testar no Swagger](http://localhost:8080/swagger-ui.html)
- 📋 [Pesquisa de UX](https://forms.gle/x6pCD8qHoaumkivP9)

### Para DevOps
- 🐳 [Deploy com Docker](Docker-Guia-Completo)
- ☁️ [Deploy Oracle Cloud](Deploy-Oracle-Cloud)
- 📊 [Monitoramento](Monitoramento)

---

## 📊 Status do Projeto

| Métrica | Valor |
|---------|-------|
| **Testes** | 304/304 ✅ (100%) |
| **Cobertura Python** | 87% |
| **Cobertura Java** | Em análise |
| **Containers** | 4 serviços |
| **Tempo de Build** | ~45s |
| **Tempo de Testes** | ~1.5s |

---

## 🛠️ Stack Tecnológico

### Backend
- ☕ **Java 17** + Spring Boot 3.2.12
- 🍃 Spring Security, Validation, Web
- 📚 SpringDoc OpenAPI (Swagger)

### ML Integration  
- 🐍 **Python 3.11** + Flask 3.0
- 🔄 Gunicorn (4 workers)
- ✅ Pydantic, Pytest

### DevOps
- 🐳 **Docker** 28.5+ & Docker Compose 2.40+
- ⚙️ Maven 3.9, JUnit 5
- 🔧 GitHub Actions

---

## 🤝 Como Contribuir

1. 📖 Leia o [Guia de Contribuição](Contribuindo)
2. 🍴 Faça um fork do projeto
3. 🌿 Crie uma branch (`feature/amazing-feature`)
4. ✅ Adicione testes
5. 📝 Commit seguindo [Conventional Commits](https://www.conventionalcommits.org/)
6. 🚀 Abra um Pull Request

---

## 📞 Suporte

Precisa de ajuda?

- 📧 **Email**: [Criar Issue](https://github.com/Mateus-Redivo/FlightOnTime/issues)
- 💬 **Discussões**: [GitHub Discussions](https://github.com/Mateus-Redivo/FlightOnTime/discussions)
- 📚 **Docs**: Navegue pela wiki à esquerda
- 🐛 **Bugs**: [Reportar Bug](https://github.com/Mateus-Redivo/FlightOnTime/issues/new?template=bug_report.md)

---

## 📄 Licença

Este projeto está licenciado sob a **MIT License** - veja [LICENSE](https://github.com/Mateus-Redivo/FlightOnTime/blob/main/LICENSE) para detalhes.

---

<div align="center">

**✨ Desenvolvido com ❤️ pela equipe FlightOnTime**

[![Tests](https://github.com/Mateus-Redivo/FlightOnTime/actions/workflows/tests.yml/badge.svg)](https://github.com/Mateus-Redivo/FlightOnTime/actions/workflows/tests.yml)
[![Docker Build](https://github.com/Mateus-Redivo/FlightOnTime/actions/workflows/docker.yml/badge.svg)](https://github.com/Mateus-Redivo/FlightOnTime/actions/workflows/docker.yml)
[![Oracle Cloud Ready](https://img.shields.io/badge/Oracle%20Cloud-Ready-F80000?style=flat&logo=oracle&logoColor=white)](https://www.oracle.com/cloud/)

</div>

