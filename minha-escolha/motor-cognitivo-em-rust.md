# Motor Cognitivo em Rust

> Proposta e decisão arquitetural para adotar **frameworks em Rust** na construção do **motor cognitivo e dos serviços de alta performance** do projeto, atendendo aos requisitos práticos da disciplina de **Computação Cognitiva**.

---

## 📌 Decisão Arquitetural: Migração para Frameworks Rust

Devido ao **tempo de resposta mais elevado observado em Java e PHP**, optou-se por adotar **frameworks em Rust** para o núcleo de processamento e APIs do projeto, reduzindo o tempo de resposta para a casa dos **milésimos de segundos**. Além do ganho expressivo de latência, a escolha também foi motivada pelo **tamanho total reduzido dos arquivos no servidor VPS** (binário único compilado, sem necessidade de *runtimes* pesados ou grandes árvores de dependências).

### Por que usar Rust?
- **Latência em milésimos de segundo:** frameworks assíncronos em Rust eliminam o *overhead* de *runtimes* interpretados ou pausas de *Garbage Collector* (como na JVM), garantindo respostas consistentes em milissegundos.
- **Menor footprint em servidor VPS:** o deploy consiste em um executável enxuto, reduzindo drasticamente o espaço ocupado em disco, o consumo de RAM e a complexidade de ambiente na VPS em comparação com stacks Java/PHP.
- **Eficiência de memória:** estruturas compactas em memória (grafos, matrizes esparsas, janelas deslizantes) permitem processar milhares de eventos por segundo com baixo uso de CPU.
- **Segurança e confiabilidade:** tipagem forte e *ownership* reduzem falhas de concorrência (*data races*) em pipelines contínuos.

---

## 🎯 Visão Geral e Arquitetura Desacoplada

A arquitetura separa o **Front-end / Interface** do **Motor Cognitivo e API em Rust**, comunicando-se via **API REST (JSON)**:

- **Interface / Aplicação Cliente (Front-end ou módulos integrados):** consome os endpoints JSON para exibir recomendações, alertas e dashboards administrativos.
- **Motor Cognitivo e API (Frameworks Rust):** concentra a ingestão rápida, cálculo em memória, inferência e entrega das respostas em milésimos de segundo diretamente na VPS.

```mermaid
flowchart LR
    U["Usuário / Navegador"] --> APP["Front-end / Aplicação Cliente"]
    APP -- "POST /events ou /infer (JSON)" --> RUST["Motor Cognitivo e API<br/>(Frameworks Rust: Axum/Actix + Estado em Memória)"]
    RUST -- "Respostas em ms + Score de Confiança" --> APP
    RUST --> FALLBACK{"Confiança < 70%?"}
    FALLBACK -- "Sim" --> FB["Fallback Seguro<br/>(Mais vendidos / Revisão humana)"]
```

---

## Opção 1: Sistema de Recomendação em Tempo Real para E-commerce

### Como funciona
Enquanto o usuário navega pela loja virtual, cada interação (visualização de produto, adição ao carrinho, busca ou compra) é enviada como evento leve ao motor. O sistema calcula em tempo real:
1. **Produtos complementares** (*cross-sell* / "quem comprou este item também levou").
2. **Sinal de intenção de abandono de carrinho**, permitindo que a loja dispare uma ação preventiva (ex.: sugestão de item alternativo, frete ou cupom).

### Divisão de Responsabilidades
- **Papel do Rust:**
  - Mantém o **grafo de produtos** ou **matriz de similaridade/co-ocorrência** em memória.
  - Atualiza pesos de afinidade conforme os eventos chegam e responde consultas em milissegundos sem gargalo de *Garbage Collector*.
  - Aplica limiar de confiança: se o histórico do item ainda for insuficiente (*cold start*), retorna `fallback: true` para a aplicação exibir os itens mais populares da categoria.
- **Papel da Camada Cliente / Front-end:**
  - Apresenta o e-commerce (catálogo, checkout, interface) e envia eventos de navegação de forma assíncrona.
  - Exibe o *widget* de recomendação consumindo o endpoint JSON do serviço em Rust com resposta em milésimos de segundo.

### Exemplo de Contrato de API (`POST /v1/recommend`)

**Requisição:**
```json
{
  "session_id": "sess_98412",
  "current_product_id": "SKU-1042",
  "cart_product_ids": ["SKU-1042", "SKU-2088"],
  "limit": 3
}
```

**Resposta:**
```json
{
  "recommendations": [
    { "product_id": "SKU-3015", "score": 0.89, "reason": "co_occurrence" },
    { "product_id": "SKU-1190", "score": 0.76, "reason": "category_affinity" }
  ],
  "abandonment_risk": {
    "score": 0.32,
    "level": "low"
  },
  "fallback_applied": false,
  "latency_ms": 1.4
}
```

### Abordagem Cognitiva e Métricas
- **Técnica:** Filtragem colaborativa baseada em itens (*Item-to-Item*), similaridade por cosseno e decaimento temporal para eventos recentes.
- **Métricas para apresentação:**
  - **Precisão@K / Recall@K:** avaliadas em histórico simulado ou dividido em treino/teste.
  - **CTR (Taxa de Cliques)** no *widget* de recomendação.
  - **Latência p95 / p99** do serviço em Rust sob carga.

---

## Opção 2: Triagem Cognitiva de Logs e Detecção de Anomalias

### Como funciona
Um agente consome fluxos contínuos de logs de servidores (HTTP status, tempo de resposta, rotas acessadas) ou transações financeiras/pedidos. O motor aprende o comportamento basal (*baseline*) por janela de tempo, identifica padrões anômalos e classifica a gravidade do incidente.

### Divisão de Responsabilidades
- **Papel do Rust:**
  - Realiza a **ingestão massiva** e o *parsing* estruturado de logs brutos (texto não estruturado → evento tipado).
  - Executa inferência leve de detecção de anomalias em janela deslizante (ex.: variação brusca de erros `5xx`, picos de latência ou volume atípico de tentativas de compra/login) com consumo mínimo de CPU.
  - Classifica cada ocorrência com severidade (`normal`, `warning`, `critical`) e nível de confiança.
- **Papel da Camada Cliente / Dashboard:**
  - Exibe o **dashboard de monitoramento**, relatórios gerenciais, histórico de incidentes e disparo de alertas (e-mail / webhook) a partir dos eventos filtrados e enriquecidos pelo Rust.

### Exemplo de Contrato de API (`POST /v1/logs/analyze`)

**Requisição:**
```json
{
  "service": "checkout-api",
  "timestamp": "2026-12-14T19:00:00Z",
  "latency_ms": 1850,
  "status_code": 502,
  "raw_message": "upstream timed out while connecting to payment gateway"
}
```

**Resposta:**
```json
{
  "anomaly_detected": true,
  "anomaly_score": 0.94,
  "severity": "critical",
  "confidence": 0.91,
  "category": "gateway_timeout_spike",
  "requires_human_review": false
}
```

### Abordagem Cognitiva e Métricas
- **Técnica:** Estatística adaptativa em janela deslizante (*Z-score* / EWMA — média móvel exponencialmente ponderada) combinada com classificação de padrões de erro.
- **Métricas para apresentação:**
  - **Precisão e Recall** na detecção de incidentes simulados (evitando excesso de falsos positivos).
  - **Taxa de eventos processados/segundo (throughput)** e uso de memória do binário Rust.
  - **Casos de borda:** demonstração de eventos ambíguos enviados para revisão humana quando `confidence < 0.70`.

---

## 🦀 Stack Sugerida em Rust

| Camada | Crates Recomendadas | Finalidade |
| :--- | :--- | :--- |
| **Servidor HTTP / API** | `axum` + `tokio` | Endpoints assíncronos de alta vazão |
| **Serialização** | `serde` + `serde_json` | Entrada e saída estruturada em JSON |
| **Estruturas em Memória** | `dashmap`, `petgraph` | Acesso concorrente e grafos de afinidade |
| **Cálculo / ML Leve** | `ndarray`, `linfa` ou `candle` | Operações vetoriais, similaridade e modelos |
| **Observabilidade** | `tracing` + `tracing-subscriber` | Logs estruturados e medição de latência |

---

## ✅ Próximos Passos para Implementação

1. **Definir qual das duas opções** será o entregável principal da disciplina (ou se a Opção 1 será o foco principal com telemetria inspirada na Opção 2).
2. **Congelar o contrato JSON** entre o serviço em Rust e a camada cliente/front-end.
3. **Preparar um dataset inicial** (histórico sintético ou real anonimizado de produtos/cliques ou logs) para calibrar os parâmetros e gerar métricas de avaliação.
4. **Implementar o MVP da API em Rust** com endpoint `/health`, endpoint de inferência e tratamento explícito de incerteza (*fallback* quando a confiança for baixa).
