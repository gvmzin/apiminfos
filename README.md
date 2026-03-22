# Experiência com Azure API Management (APIM)

## 📋 Índice
- [O que é APIM?](#o-que-é-apim)
- [Casos de Uso](#casos-de-uso)
- [Benefícios](#benefícios)
- [Arquitetura e Componentes](#arquitetura-e-componentes)
- [Guia Passo a Passo](#guia-passo-a-passo)
- [Preços e Planos](#preços-e-planos)
- [Boas Práticas](#boas-práticas)
  - [Segurança](#-segurança)
  - [CORS](#-cors-cross-origin-resource-sharing)
  - [Monitoramento](#-monitoramento)
  - [Arquitetura](#-arquitetura)
  - [Governança](#-governança)
- [Conclusão](#conclusão)

---

## O que é APIM?

**Azure API Management (APIM)** é um serviço gerenciado na nuvem que permite que você publique, gerencie, proteja e monitore suas APIs de forma centralizada. Ele funciona como um intermediário entre seus consumidores de APIs e seus serviços de backend.

O APIM fornece uma solução completa para o ciclo de vida das APIs, desde a criação até a deprecação, oferecendo ferramentas robustas de segurança, monitoramento e análise.

### Por que o APIM?

Imagine que você tenha vários serviços backend e diversos clientes consumindo suas APIs. Sem ferramenta centralizada, você teria que:
- Gerenciar autenticação em cada serviço
- Monitorar logs separadamente
- Implementar throttling manualmente
- Documentar APIs de forma dispersa

O APIM centraliza tudo isso em uma plataforma única e gerenciada.

---

## Casos de Uso

### 1. **Integração de Múltiplos Serviços**
Consolidar APIs de diferentes microserviços, monolitos legados e serviços de terceiros em um único ponto de entrada.

### 2. **Acelerar Transformação Digital**
Expor serviços internos de forma segura e controlada para consumidores externos.

### 3. **Parceiros e Integrações B2B**
Fornecer APIs para parceiros comerciais com níveis de acesso específicos e monitoramento detalhado.

### 4. **Modernizar Aplicações Legadas**
Envolver APIs legadas com funcionalidades modernas de segurança e throttling sem modificar o código original.

### 5. **Developer Experience**
Oferecer portal de desenvolvedor com documentação automática, testes interativos e gerenciamento de chaves de API.

### 6. **Monetização de APIs**
Implementar diferentes camadas de consumo (planos) e cobrar com base no uso da API.

---

## Benefícios

### 🔐 Segurança
- **Autenticação e Autorização**: Suporte para OAuth 2.0, JWT, certificados
- **Rate Limiting**: Proteja seus backends contra abuso
- **DDoS Protection**: Integração com proteção de rede Azure
- **Criptografia**: Tudo em trânsito via HTTPS/TLS

### 📊 Monitoramento e Analytics
- **Log Analytics Integrado**: Monitore requisições, latências e erros
- **Application Insights**: Inteligência profunda sobre uso das APIs
- **Alertas em Tempo Real**: Configure notificações para anomalias

### 🚀 Performance
- **Cache Interno**: Reduz latência e carga nos backends
- **Distribuição Global**: Implante em múltiplas regiões
- **Escalamento Automático**: Gerencie picos de tráfego automaticamente

### 👨‍💼 Governança
- **Versionamento de APIs**: Gerencie múltiplas versões simultaneamente
- **Políticas Centralizadas**: Aplique regras consistentes
- **Auditoria Completa**: Rastreie todas as operações

### 💼 Developer Experience
- **Portal do Desenvolvedor**: Interface auto-hospedada para consumidores
- **Documentação Automática**: Swagger/OpenAPI support
- **Testes Integrados**: Teste APIs diretamente no portal

---

## Arquitetura e Componentes

```
┌─────────────────────────────────────────────────────────┐
│                    Consumidores de API                   │
│           (Apps móveis, web, parceiros, etc)             │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
        ╔════════════════════════════╗
        ║   Azure API Management    ║
        ║                           ║
        ║  • Gateway                ║
        ║  • Portal Dev             ║
        ║  • Políticas              ║
        ║  • Analytics              ║
        ╚═════┬══════════┬══════════╝
              │          │
        ┌─────▼──┐  ┌────▼──────┐
        │Backend  │  │Integração  │
        │Services │  │Terceiros   │
        └────────┘  └────────────┘
```

### Componentes Principais

| Componente | Descrição |
|-----------|----------|
| **API Gateway** | Ponto de entrada que roteia requisições aos backends |
| **Portal Developer** | Interface para consumidores descoberirem e testarem APIs |
| **Publisher Portal** | Painel administrativo para gerenciar APIs |
| **Políticas** | Regras aplicadas ao fluxo de requisições (throttling, cache, etc) |
| **Produtos** | Agrupamentos lógicos de APIs com políticas específicas |
| **Assinaturas** | Contas de consumidores para rastreamento de uso |

---

## Guia Passo a Passo

### Passo 1: Conceitos Básicos

Antes de começar, entenda os conceitos principais:
- **API**: Serviço que você quer expor
- **Operação**: Um endpoint específico da API (ex: GET /users)
- **Produto**: Agrupamento de APIs com políticas (ex: "Premium", "Free")
- **Política**: Regra aplicada ao processamento de requisições

### Passo 2: Criar a Instância de APIM

Acesse o Azure Portal e clique em "Criar um recurso" → "API Management"

#### 2.1 Aba "Basics" - Detalhes Fundamentais

![Basics Configuration](createAPIMBasics.png)

Nesta etapa, você define:

- **Subscription**: Selecione sua assinatura Azure
- **Resource Group**: Crie ou selecione um grupo existente (ex: `labioapimgvm`)
- **Região**: Escolha a localidade (ex: Central US)
- **Resource name**: Nome único da instância (ex: `rscrlabdioapim`)
- **Organization name**: Nome da sua organização (ex: `test`)
- **Administrator email**: Email do administrador (ex: `gustavomoraispgvm@gmail.com`)
- **Pricing tier**: Selecione o plano (recomendado: começar com "Developer")

**Considerações:**
- O nome da instância deve ser único globalmente
- A região afeta latência e disponibilidade
- O pricing tier pode ser mudado depois

### Passo 3: Configurar Segurança e Identidade

#### 3.1 Managed Identity

![Managed Identity](CreateApimManagedIdentity.png)

A identidade gerenciada permite que o APIM acesse outros recursos Azure sem armazenar credenciais:

- ✅ **System-assigned identity**: Recomendado para a maioria dos casos
  - Ciclo de vida vinculado à instância
  - Simples de gerenciar
  - Ideal para autenticação com Key Vault

**Benefícios:**
- Sem credenciais em código
- Rotação automática
- Integração nativa com RBAC

### Passo 4: Monitoramento e Logging

#### 4.1 Monitor + Secure

![Monitor and Log Analytics](CreateApimMonitorLogAnalytics.png)

Ative Log Analytics para visibilidade completa:

- ✅ **Log Analytics**: Envie logs estruturados para análise
- ✅ **Subscription**: Associe à sua assinatura
- **Log analytics workspace**: Crie nova ou selecione existente

**Métricas Capturadas:**
- Latência de requisições
- Taxa de erros
- Tráfego por API/Operação
- Consumo por assinatura de usuário

### Passo 5: Configuração de Rede

#### 5.1 Networking - Conectividade

![Networking Virtual Network](CreateApimNetworkingVirtualNetwork.png)

Configure como seu APIM será acessado:

**Opções de Conectividade:**

| Tipo | Descrição | Segurança |
|------|----------|----------|
| **None** (Público) | Acessível da internet | Controle via políticas Azure |
| **Virtual Network** | Isolado em VNet Azure | Isolamento de rede completo |
| **Private Endpoint** | Conexão privada via Link Privado | Máxima segurança |

![Networking Private Endpoint](CreateApimNetworkingPrivateEndpoint.png)

**Recomendações:**
- **Desenvolvimento**: "None" (público)
- **Produção de Equipe**: "Virtual Network"
- **Produção com Segurança Alta**: "Private Endpoint"

### Passo 6: Tags e Organização

#### 6.1 Tags

![Tags Configuration](CreateApimTags.png)

Aplique tags para organização e faturamento:

```
Exemplo:
- Name: environment
  Value: production

- Name: cost-center
  Value: engineering

- Name: project
  Value: mobile-app
```

**Benefícios:**
- Rastreamento de custos
- Filtros em Resource Groups
- Políticas de governança

### Passo 7: Review e Deploy

- ✅ Revise todas as configurações
- ✅ Clique "Create" para iniciar a implantação
- ⏱️ Aguarde 15-20 minutos para conclusão

Após criação, você terá acesso ao:
- **API Gateway URL**: `https://suainstancia.azure-api.net`
- **Publisher Portal**: Gerenciar APIs
- **Developer Portal**: Consumidores de APIs

---

## Preços e Planos

### Comparação de Planos

![Pricing Tiers](CreateApimPricingTier.png)

| Aspecto | Consumption | Developer | Basic | Standard | Premium |
|--------|-------------|-----------|-------|----------|---------|
| **Custo Base** | ❌ Não | $ | $$ | $$$ | $$$$ |
| **SLA** | Nenhum | Nenhum | 99,95% | 99,95% | 99,99% |
| **Max Scale-out** | 1 | 1 | 2 | 4 | 10+ |
| **Suporte** | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Portal Dev** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Azure AD** | ❌ | ❌ | ✅ | ✅ | ✅ |
| **VNet** | ❌ | ❌ | ❌ | ✅ | ✅ |

### Detalhamento por Plano

#### **Consumption** - Serverless
- ✅ Pay-per-call (sem custo mínimo)
- ✅ Escala automática ilimitada
- ❌ Sem SLA
- **Ideal para**: Apps serverless, bots, uso esporádico

#### **Developer** 
- 💰 ~$40/mês
- ⚠️ Sem SLA
- ✅ Perfeito para aprendizado e desenvolvimento
- ❌ Não recomendado para produção

#### **Basic**
- 💰 ~$100/mês + custo por API
- ✅ SLA 99,95%
- ✅ Suporte básico
- ✅ Adequado para equipes pequenas

#### **Standard**
- 💰 ~$500/mês
- ✅ SLA 99,95%
- ✅ Suporte profissional
- ✅ Autoescale até 4 unidades
- ✅ Integração VNet
- **Ideal para**: Produção de médio porte

#### **Premium**
- 💰 ~$1500/mês
- ✅ SLA 99,99%
- ✅ Suporte 24/7
- ✅ Escala até 10+ unidades
- ✅ Múltiplas regiões
- ✅ Isolamento dedicado
- **Ideal para**: Produção crítica

### Estimativa de Custos

**Cenário 1: Startup em Desenvolvimento**
```
Plano: Consumption
Requisições: 100k/mês
Custo: ~$50/mês
```

**Cenário 2: Produção de Médio Porte**
```
Plano: Standard
Base: $500/mês
Requisições: 10M/mês: +$500/mês
Total: ~$1000/mês
```

**Cenário 3: Produção Crítica Global**
```
Plano: Premium (2 regiões)
Base: $3000/mês (2x $1500)
APIs: +$200/mês
Total: ~$3200/mês
```

---

## Boas Práticas

### ✅ Segurança

1. **Sempre use HTTPS**
   ```xml
   <policies>
     <inbound>
       <check-header name="Authorization" failed-check-httpcode="401" />
     </inbound>
   </policies>
   ```

2. **Implemente Rate Limiting**
   ```xml
   <rate-limit calls="100" renewal-period="60" />
   ```

3. **Use Managed Identity** para acesso a recursos Azure

4. **Configure Web Application Firewall (WAF)** em frente ao APIM

### 🌐 CORS (Cross-Origin Resource Sharing)

**O que é CORS?**

CORS é um mecanismo de segurança que controla como aplicações web em um domínio podem acessar recursos em outro domínio. Por padrão, os navegadores bloqueiam requisições cross-origin por segurança (Same-Origin Policy).

**Por que é importante?**
- Sua API pode estar em `api.seudominio.com`
- Seu frontend pode estar em `app.seudominio.com` ou `seudominio.com`
- Sem CORS configurado, requisições JavaScript do frontend falham

**Configuração no APIM:**

```xml
<policies>
  <inbound>
    <cors allow-credentials="true">
      <allowed-origins>
        <origin>https://seudominio.com</origin>
        <origin>https://app.seudominio.com</origin>
        <origin>https://parceiro.com</origin>
      </allowed-origins>
      <allowed-methods>
        <method>GET</method>
        <method>POST</method>
        <method>PUT</method>
        <method>DELETE</method>
      </allowed-methods>
      <allowed-headers>
        <header>Content-Type</header>
        <header>Authorization</header>
        <header>X-Custom-Header</header>
      </allowed-headers>
      <expose-headers>
        <header>X-Total-Count</header>
        <header>X-Page-Number</header>
      </expose-headers>
    </cors>
  </inbound>
</policies>
```

**Boas Práticas CORS:**

1. **Seja específico com origens**
   - ❌ Evite: `<origin>*</origin>` (permite qualquer domínio)
   - ✅ Melhor: Lista explícita de domínios autorizados

2. **Limpe os métodos permitidos**
   - Configure apenas os métodos necessários (GET, POST, etc)
   - Restrinja DELETE e PUT para endpoints específicos

3. **Proteja headers sensíveis**
   - Não exponha `Authorization`, `Cookie`, etc
   - Use `expose-headers` só para dados necessários

4. **Teste em diferentes ambientes**
   ```bash
   # Terminal - Teste CORS
   curl -H "Origin: https://seudominio.com" \
        -H "Access-Control-Request-Method: GET" \
        -X OPTIONS https://sua-instancia.azure-api.net/api/users \
        -v
   ```

5. **Cache de preflight**
   - Requisições OPTIONS podem ser caras
   - Configure política de cache para preflight requests

### 📊 Monitoramento

1. **Configure Alertas** para anomalias
2. **Use Application Insights** integrado
3. **Analise logs regularmente** em Log Analytics
4. **Estabeleça SLAs** e monitore cumprimento

### 🏗️ Arquitetura

1. **Versionamento de APIs**: Use `/v1/`, `/v2/` nas rotas
2. **Produtos Estratégicos**: Agrupe APIs por cliente/caso de uso
3. **Políticas Reutilizáveis**: Use fragments de política
4. **Gateway Cache**: Implemente para respostas frequentes

### 👨‍💼 Governança

1. **Documentação**: Mantenha OpenAPI/Swagger atualizado
2. **Revisão de Acesso**: Audite periodicamente quem acessa o quê
3. **Deprecação Gradual**: Avise consumidores antes de remover APIs
4. **Backup**: Use Git para versionamento de políticas e configurações

---

## Conclusão

O **Azure API Management** é uma solução robusta e madura para gerenciar o ciclo de vida completo de APIs em produção. Com este projeto, você experimentou:

- ✅ Criação e configuração básica
- ✅ Implementação de segurança com Managed Identity
- ✅ Monitoramento com Log Analytics
- ✅ Opções de conectividade (VNet/Private Endpoint)
- ✅ Análise de modelos de preço

### Próximos Passos Recomendados

1. **Publicar sua primeira API** no APIM
2. **Explorar Políticas** (cache, throttling, transformação)
3. **Customizar Portal Developer** com branding
4. **Implementar Autenticação OAuth2** para consumidores
5. **Configurar CI/CD** para entrega de APIs

### Recursos Adicionais

- [Documentação oficial APIM](https://learn.microsoft.com/azure/api-management/)
- [Exemplos de Políticas](https://learn.microsoft.com/azure/api-management/api-management-policies)
- [Comunidade Azure](https://stackoverflow.com/questions/tagged/azure-api-management)

---

**Versão**: 1.0  
**Data**: Março 2026  
**Autor**: Experiência Prática com Azure APIM
