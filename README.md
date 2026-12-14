# Computação Cognitiva

Repositório de estudos, anotações e projetos da disciplina de **Computação Cognitiva**.

## 👨‍🏫 Informações Acadêmicas

| Campo | Detalhe |
| :--- | :--- |
| **Instituição** | FATEC-FV - Faculdade de Tecnologia de Ferraz de Vasconcelos |
| **Curso** | Análise e Desenvolvimento de Sistemas (ADS) |
| **Disciplina** | Computação Cognitiva |
| **Professor** | Lúcio Nunes |
| **Aluno** | Josias C Sobrinho |

---

## 📂 Estrutura do Repositório

- [`README.md`](README.md). Visão geral da disciplina, fundamentos teóricos e guia de estudo prático.
- [`sugestoes.md`](sugestoes.md). Catálogo de ideias de projetos aplicados para ADS, comparativo de complexidade e critérios de avaliação.
- [`minha-escolha/motor-cognitivo-em-rust.md`](minha-escolha/motor-cognitivo-em-rust.md). Proposta e decisão arquitetural: adoção de frameworks **Rust** para o motor cognitivo e APIs de alta performance (respostas em milissegundos e menor *footprint* em VPS).

---

## 🧠 Introdução à Computação Cognitiva

> Em **Análise e Desenvolvimento de Sistemas (ADS)**, a Computação Cognitiva foca na criação de sistemas capazes de simular aspectos do raciocínio humano, interpretando dados não estruturados, aprendendo padrões e apoiando a tomada de decisão, por meio da combinação de Inteligência Artificial, Ciência de Dados e integração de APIs cognitivas em aplicações reais.

### Fluxo Geral de um Sistema Cognitivo

```mermaid
flowchart LR
    A["Dados Brutos<br/>(Texto, Logs, Cliques, Imagens)"] --> B["Pré-processamento<br/>e Estruturação"]
    B --> C["Motor Cognitivo<br/>(ML, PLN, Regras, Similaridade)"]
    C --> D{"Confiança >= Limiar?"}
    D -- "Sim" --> E["Resposta / Decisão<br/>via API"]
    D -- "Não" --> F["Revisão Humana<br/>ou Fallback Seguro"]
    E --> G["Feedback e<br/>Melhoria Contínua"]
    F --> G
```

---

## 📚 Fundamentos e Conceitos Centrais

- **Dados, informação e conhecimento:** diferença prática entre dado bruto (eventos isolados), informação contextualizada (dados organizados), conhecimento (padrões compreendidos) e tomada de decisão automatizada.
- **Bases interdisciplinares:** noções de psicologia cognitiva, representação de conhecimento e estratégias para lidar com ambiguidade, incerteza e contexto em sistemas computacionais.
- **IA tradicional vs. computação cognitiva:** enquanto sistemas tradicionais dependem de regras rígidas e determinísticas, sistemas cognitivos ampliam a capacidade humana de análise (assistentes, sistemas de recomendação, busca semântica) aprendendo com os dados.

---

## 🛠️ Técnicas e Modelos Aplicados

- **Aprendizado de Máquina (*Machine Learning*):** tarefas supervisionadas e não supervisionadas, incluindo regressão, classificação, agrupamento (*clustering*) e árvores de decisão.
- **Mineração e análise de dados:** etapas do ciclo de dados, preparação, limpeza, análise exploratória (EDA) e avaliação de desempenho com métricas adequadas.
- **Processamento de Linguagem Natural (PLN):** compreensão de texto, identificação de intenção, análise de sentimento, extração de entidades, *chatbots* e assistentes conversacionais (incluindo abordagens como *RAG*).
- **Percepção (visão e áudio):** reconhecimento de padrões em imagens, documentos (OCR) e sinais de fala, conforme aplicabilidade na ementa.

---

## ⚙️ Engenharia e Prática para ADS

- **Consumo de APIs e serviços de IA:** integração de modelos locais ou serviços cognitivos em nuvem via REST/gRPC e SDKs dentro de aplicações web, mobile ou back-end.
- **Pipelines de dados:** coleta, validação, transformação e envio confiável de dados para motores de inferência ou bases de conhecimento.
- **Limites, vieses e ética:** tratamento de alucinações e erros de modelo, privacidade/LGPD, explicabilidade e validação humana (*human-in-the-loop*) antes de decisões críticas.

---

## 🚀 Como Estudar de Forma Prática

1. **Monte um mini-projeto aplicado:** crie uma API ou serviço que classifique chamados, responda dúvidas sobre uma base específica ou recomende itens com base em histórico de uso.
2. **Pratique com dados reais:** treine e avalie modelos simples (classificação, regressão ou similaridade) focando na qualidade dos dados de entrada e em métricas objetivas de erro.
3. **Desacople o motor da interface:** mantenha o processamento cognitivo isolado em um serviço/API bem definido, facilitando testes, troca de modelos e integração com diferentes front-ends.
4. **Acompanhe a ementa da instituição:** alinhe a profundidade matemática e de programação aos objetivos da disciplina (equilibrando fundamentos de mineração/algoritmos com engenharia de integração).
