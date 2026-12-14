# Sugestões de Projetos: Computação Cognitiva (ADS)

> Os melhores projetos para **Computação Cognitiva** em Análise e Desenvolvimento de Sistemas (ADS) resolvem um problema real de negócio combinando **processamento de dados não estruturados** (texto, imagem, logs ou histórico de navegação), **inferência** e **entrega via API ou interface funcional**.

Abaixo estão sugestões organizadas por eixo técnico para facilitar a escolha conforme a ementa da disciplina e o perfil da equipe.

---

## 1. Processamento de Linguagem Natural (PLN) e RAG

### Assistente de Triagem e Suporte Técnico (RAG)
- **Como funciona:** indexa manuais internos, políticas ou PDFs técnicos e responde dúvidas de funcionários ou clientes citando a fonte exata, reduzindo respostas inventadas (alucinações).
- **Entrada / Saída:** pergunta em linguagem natural → resposta contextualizada com trechos e referências de origem.
- **Abordagem sugerida:** *chunking* de documentos, geração de *embeddings*, busca vetorial + modelo de linguagem (local ou API).

### Classificador Automático de Chamados e Sentimento
- **Como funciona:** API que recebe mensagens de atendimento ou avaliações de e-commerce, classifica a urgência, identifica o sentimento (`positivo`, `neutro`, `crítico`) e encaminha para o setor responsável.
- **Entrada / Saída:** texto livre do usuário/cliente → JSON com categoria, sentimento, prioridade e nível de confiança.
- **Abordagem sugerida:** TF-IDF + Regressão Logística/SVM ou modelos pré-treinados de classificação de texto.

### Extrator Inteligente de Dados de Documentos
- **Como funciona:** lê currículos, contratos ou notas fiscais em texto/PDF e converte informações não estruturadas em um JSON padronizado pronto para persistência em banco de dados.
- **Entrada / Saída:** documento bruto → esquema JSON validado (nomes, datas, valores, itens).
- **Abordagem sugerida:** NER (*Named Entity Recognition*), expressões regulares híbridas ou extração estruturada via LLM/modelos locais.

---

## 2. Ciência de Dados e Apoio à Decisão (*Machine Learning*)

### Sistema de Recomendação Híbrido
- **Como funciona:** motor de recomendação para lojas ou catálogos que sugere produtos complementares combinando histórico de compras (filtragem colaborativa) e descrição dos itens (filtragem baseada em conteúdo).
- **Entrada / Saída:** ID do usuário/sessão + contexto do carrinho → lista ranqueada de produtos com *score* de afinidade.
- **Abordagem sugerida:** matriz de co-ocorrência, similaridade por cosseno e grafo de relacionamento entre itens.

### Previsão de Ruptura de Estoque ou Demanda
- **Como funciona:** modelo preditivo que analisa histórico de vendas, sazonalidade e dia da semana para alertar quando um produto tende a acabar antes do prazo de reposição.
- **Entrada / Saída:** série histórica de vendas e *lead time* → previsão de demanda e alerta preventivo de reposição.
- **Abordagem sugerida:** regressão linear/múltipla, árvores de decisão (Random Forest / XGBoost) ou séries temporais.

### Detector de Anomalias em Logs ou Transações
- **Como funciona:** sistema que aprende o padrão normal de acesso ou operação de uma aplicação e dispara alertas quando identifica comportamentos atípicos (picos de erro, latência anormal ou indícios de fraude).
- **Entrada / Saída:** fluxo contínuo de eventos/logs → eventos classificados com gravidade (`normal`, `atenção`, `crítico`) e *score* de anomalia.
- **Abordagem sugerida:** estatística em janela deslizante (*Z-score*, EWMA), *Isolation Forest* ou agrupamento (*clustering*).

---

## 3. Visão Computacional e Percepção

### Conferência Visual de Itens ou EPIs
- **Como funciona:** aplicação que analisa imagens de câmera para verificar se um operador está usando equipamentos de segurança (capacete, colete) ou para contar itens padronizados em uma bancada.
- **Entrada / Saída:** imagem ou frame de vídeo → lista de objetos detectados com *bounding boxes* e status de conformidade.
- **Abordagem sugerida:** detecção de objetos com modelos pré-treinados (ex.: YOLO / ONNX Runtime).

### Leitor e Validador de Documentos / Etiquetas
- **Como funciona:** pipeline que captura a foto de uma etiqueta ou comprovante, aplica OCR e valida automaticamente se os dados conferem com o pedido cadastrado no sistema.
- **Entrada / Saída:** imagem da etiqueta + dados esperados → resultado da validação (`aprovado`, `divergente`, `ilegível`).
- **Abordagem sugerida:** pré-processamento de imagem (contraste/binarização) + OCR + comparação aproximada (*fuzzy matching*).

---

## 📊 Comparativo Rápido para Escolha

| Projeto | Foco Principal | Complexidade | Destaque na Apresentação |
| :--- | :--- | :--- | :--- |
| **Assistente RAG sobre PDFs** | Busca semântica + PLN | Baixa a Média | Respostas precisas com citação da fonte |
| **Triagem de Chamados** | Classificação de texto | Baixa | Integração fácil com front-end ou *webhook* |
| **Extrator de Documentos** | PLN / Estruturação de dados | Baixa a Média | Conversão imediata de texto solto em JSON |
| **Recomendação Híbrida** | Filtragem colaborativa / Grafos | Média | Impacto direto em conversão de e-commerce |
| **Previsão de Estoque** | Regressão / Séries temporais | Média | Alto valor prático para comércio e gestão |
| **Detector de Anomalias** | Séries temporais / *Clustering* | Média | Monitoramento contínuo e alertas em tempo real |
| **Conferência Visual (Visão)** | Detecção de objetos / OCR | Média a Alta | Demonstração ao vivo de alto impacto visual |

---

## 🏆 O que Costuma Garantir Nota Máxima na Avaliação

- **Arquitetura desacoplada:** separe claramente o **motor cognitivo** (API responsável por processar e inferir) da **interface do usuário** ou sistema transacional.
- **Métricas claras e honestas:** apresente taxa de acerto, matriz de confusão, latência/tempo de resposta e também casos reais em que o modelo falha.
- **Tratamento de incerteza (*Human-in-the-loop*):** defina um **limiar de confiança** (ex.: se a certeza for menor que `70%`, o sistema encaminha para revisão humana ou usa um *fallback* seguro em vez de "chutar").
- **Reprodutibilidade:** documente como executar o projeto localmente, quais dados foram utilizados e exemplos de requisição/resposta da API.

---

## 🧭 Checklist para Definição da Arquitetura

Antes de iniciar a implementação, alinhe os três pontos abaixo:

1. **Stack e linguagem:** qual linguagem será usada no motor cognitivo e na aplicação principal (ex.: Python, Rust, Java, PHP)?
2. **Execução dos modelos:** o projeto rodará com modelos/algoritmos **locais/offline** ou consumirá **APIs na nuvem**?
3. **Treinamento:** a disciplina exige **treinamento de modelo próprio** com dataset específico ou aceita o uso de **modelos pré-treinados** e heurísticas estatísticas?

> **Direcionamento escolhido neste repositório:** veja a proposta técnica em [`minha-escolha/motor-cognitivo-em-rust.md`](minha-escolha/motor-cognitivo-em-rust.md).
