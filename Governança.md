# 🛡️ Governança de Dados — Visão Geral

Esta página apresenta a **visão geral do modelo de Governança de Dados** do projeto, descrevendo seus **princípios, objetivos, papéis e pilares**, bem como a forma como a governança se integra ao ciclo de vida dos dados.

---

## 🎯 Objetivos da Governança

A Governança de Dados tem como objetivos principais:

* Garantir **qualidade, confiabilidade e integridade** dos dados
* Assegurar **padronização e consistência semântica**
* Viabilizar **uso responsável e seguro** dos dados
* Facilitar **auditoria, rastreabilidade e tomada de decisão**
* Sustentar a **escalabilidade do ecossistema analítico**

---

## 🧭 Escopo

A governança se aplica a:

* Fontes de dados (raw / source)
* Pipelines de ingestão e transformação
* Modelos analíticos (dimensões, fatos, métricas)
* Documentação e metadados
* Acessos, uso e consumo dos dados

---

## 🧱 Pilares da Governança

### 1. 📊 Qualidade de Dados

Garantia de que os dados sejam **corretos, completos, consistentes e atuais**.

Principais mecanismos:

* Testes automatizados (dbt tests)
* Monitoramento de anomalias
* Regras de validação de domínio

➡️ Página detalhada: **Qualidade de Dados**

---

### 2. 📚 Documentação e Metadados

Assegura que os dados sejam **compreensíveis e utilizáveis**.

Inclui:

* Dicionário de Dados
* dbt docs
* Wiki do projeto
* Descrições de modelos, colunas e métricas

---

### 3. 🔍 Rastreabilidade e Linhagem

Permite entender **origem, transformações e dependências** dos dados.

Ferramentas e práticas:

* `ref()` e `source()` no dbt
* dbt lineage graph
* Exposures para consumidores

---

### 4. 🔐 Segurança e Acesso

Define **quem pode acessar o quê**, garantindo uso adequado dos dados.

Inclui:

* Controle de acesso por ambiente
* Princípio do menor privilégio
* Separação entre dados sensíveis e públicos

➡️ Página detalhada: **Segurança**

---

### 5. ⚖️ Padrões e Conformidade

Garante aderência a **padrões técnicos e operacionais** definidos pelo projeto.

Inclui:

* Guia de Estilo SQL
* Padrões de Nomenclatura
* Boas Práticas dbt
* Revisões via Pull Request

---

## 👥 Papéis e Responsabilidades

### Data Owner

* Responsável pelo significado e uso do dado
* Define regras de negócio e domínios

---

### Data Steward

* Garante qualidade e documentação
* Atua na padronização e validação

---

### Data Engineer / Analytics Engineer

* Implementa pipelines e modelos
* Aplica testes e boas práticas

---

### Consumidores de Dados

* Utilizam dados conforme documentação
* Reportam inconsistências

---

## 🔄 Governança no Ciclo de Vida do Dado

```text
Fonte → Ingestão → Staging → Transformação → Modelos Analíticos → Consumo
        ↑__________________________________________________________↑
                     Governança contínua
```

A governança é **transversal**, atuando desde a origem até o consumo final.

---

## 📈 Indicadores de Governança

Exemplos de métricas de acompanhamento:

* % de modelos com testes
* % de colunas documentadas
* Incidentes de qualidade
* Tempo de resolução de erros
* Cobertura de lineage

---

## 📌 Diretrizes Gerais

* Governança deve ser **automática sempre que possível**
* Regras devem ser **claras e documentadas**
* Qualidade é responsabilidade compartilhada
* Governança não deve bloquear a evolução, mas **orientá-la**

---

## 🔗 Próximos Passos

* Detalhar **Qualidade de Dados**
* Definir políticas de **Segurança e Acesso**
* Evoluir métricas de governança
* Automatizar controles via CI/CD

---

## 📚 Referências

* DAMA-DMBOK
* Analytics Engineering Playbook
* dbt Documentation
