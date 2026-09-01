# ♿ NotebookLM: Guia de Acessibilidade, Leis e Normas Padrões
**Link da Ferramenta:** https://notebook.google.com/notebook/29c0a895-b08b-46e2-aafc-0a4e1acdad3d
## 🎯 Contexto e Objetivos

### Contexto
A acessibilidade digital e arquitetônica é um direito fundamental, respaldado por legislações rigorosas e normas técnicas detalhadas. No entanto, a consulta a esses documentos costuma ser fragmentada e complexa. Este repositório foi criado para documentar a estruturação de uma fonte de conhecimento baseada na IA **NotebookLM**, consolidando as principais legislações e normas de acessibilidade no Brasil e no mundo.

### Objetivos de Estudo
* **Centralizar o conhecimento:** Criar uma base confiável e consultável via IA sobre normas de acessibilidade.
* **Testar limites de RAG (Retrieval-Augmented Generation):** Avaliar como o NotebookLM lida com textos jurídicos e técnicos complexos.
* **Facilitar consultas rápidas:** Permitir que desenvolvedores, designers e gestores tirem dúvidas práticas sobre adequação legal e técnica de forma ágil.

---

## 📚 Curadoria de Fontes

Foram selecionadas **5 fontes abertas de referência**, cobrindo o âmbito legal e as diretrizes técnicas de acessibilidade digital e física:

1. **Lei Brasileira de Inclusão da Pessoa com Deficiência (Lei nº 13.146/2015)**
   * **Tipo:** Legislação Federal (Texto)
   * **Descrição:** Base legal que institui a LBI no Brasil, garantindo direitos de acessibilidade física e digital.
   * **Link:** [Planalto - Lei 13.146](http://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13146.htm)

2. **WCAG 2.1 (Web Content Accessibility Guidelines)**
   * **Tipo:** Norma Internacional de Acessibilidade Digital (PDF/Texto)
   * **Descrição:** Recomendação do W3C para tornar conteúdos web acessíveis a pessoas com deficiência.
   * **Link:** [W3C - WCAG 2.1 Traduzido](https://www.w3c.br/traducoes/wcag21-pt-br/)

3. **ABNT NBR 9050:2020**
   * **Tipo:** Norma Técnica de Acessibilidade Edificatória/Sinalização (PDF)
   * **Descrição:** Define critérios e parâmetros técnicos para acessibilidade a edificações, mobiliário, espaços e equipamentos urbanos.
   * **Link:** [ABNT - Guia NBR 9050](https://www.abnt.org.br/)

4. **eMAG - Modelo de Acessibilidade do Governo Eletrônico**
   * **Tipo:** Diretriz Pública Digital (PDF/Texto)
   * **Descrição:** Orientações de acessibilidade para o desenvolvimento e adaptação de sítios e portais do governo brasileiro.
   * **Link:** [Governo Digital - eMAG](https://www.gov.br/governodigital/pt-br/acessibilidade-digital)

5. **Decreto nº 5.296/2004**
   * **Tipo:** Regulamentação Geral (Texto)
   * **Descrição:** Regulamenta as Leis nº 10.048/2000 (prioridade de atendimento) e nº 10.098/2000 (promoção da acessibilidade).
   * **Link:** [Planalto - Decreto 5296](http://www.planalto.gov.br/ccivil_03/_ato2004-2006/2004/decreto/d5296.htm)

---

## 🧪 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

### Prompt Inicial vs. Prompt Otimizado

* **Evolução de Prompt 1: Requisitos Web**
  * **Prompt Inicial:** *"O que a WCAG diz sobre contraste de cores?"*
  * **Resposta Inicial:** A resposta foi genérica, citando apenas que "o contraste deve ser adequado".
  * **Prompt Refinado:** *"Com base na WCAG 2.1, quais são os valores exatos de taxa de contraste exigidos para texto normal e texto grande nos níveis AA e AAA? Cite as seções correspondentes do documento."*
  * **Resultado Otimizado:** A IA retornou com precisão os valores de `4.5:1` para texto normal (AA), `3:1` para texto grande (AA), `7:1` (AAA), indicando o critério de sucesso 1.4.3 da norma.

* **Evolução de Prompt 2: Legislação e Prazos**
  * **Prompt Inicial:** *"Qual a punição para sites que não são acessíveis?"*
  * **Resposta Inicial:** A IA misturou legislações internacionais com brasileiras.
  * **Prompt Refinado:** *"Segundo a Lei nº 13.146/2015 (LBI), qual a obrigatoriedade legal de acessibilidade para sites de empresas privadas no Brasil e quais artigos fundamentam isso?"*
  * **Resultado Otimizado:** Citou diretamente o Artigo 63 da LBI, esclarecendo a obrigatoriedade para páginas mantidas por entidades da administração pública e empresas privadas.

### Dificuldades e Aprendizados (Cicatrizes)
* **Ambiguidade Jurídica:** O NotebookLM tendia a cruzar indevidamente conceitos de "norma técnica" (ABNT) e "lei" (LBI) na mesma pergunta. **Solução:** Passou-se a delimitar o escopo explicitamente no prompt (ex: *"Apenas com base no eMAG..."*).
* **Tabelas de ABNT:** A NBR 9050 possui tabelas de dimensões físicas que sofreram perda de formatação na extração automática de texto do PDF. **Solução:** Adicionou-se ao caderno do NotebookLM um documento auxiliar em texto estruturado (Markdown) com as seções críticas de medidas (ex: rampas e sanitários).

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumos Estruturados do Assunto

| Pilar | Foco Principal | Aplicação Prática |
| :--- | :--- | :--- |
| **LBI (Lei 13.146/15)** | Direitos fundamentais e obrigatoriedade legal | Base para compliance legal e requisitos jurídicos organizacionais. |
| **WCAG 2.1** | Acessibilidade Digital em Web e Apps | Diretriz técnica para desenvolvedores e UX/UI Designers. |
| **NBR 9050 (ABNT)** | Espaços físicos, arquitetura e sinalização | Parâmetro para projetos de engenharia, arquitetura e adaptação predial. |
| **eMAG** | Padrões para o setor público digital | Checklist simplificado para aplicações e portais governamentais. |

---

### 2. Glossário de Conceitos Fundamentais

* **Acessibilidade:** Possibilidade e condição de alcance para utilização, com segurança e autonomia, de espaços, mobiliários, equipamentos urbanos, edificações, transportes, informação e comunicação.
* **Desenho Universal:** Concepção de produtos, ambientes, programas e serviços a serem usados por todas as pessoas, sem necessidade de adaptação ou de projeto específico.
* **Tecnologia Assistiva (TA):** Produtos, equipamentos, dispositivos, recursos, metodologias, estratégias, práticas e serviços que visem a promover a funcionalidade e autonomia da pessoa com deficiência.
* **Leitor de Tela:** Software utilizado por pessoas com deficiência visual para ler o conteúdo impresso na tela de um computador ou dispositivo móvel (ex: NVDA, TalkBack, VoiceOver).
* **Níveis de Conformidade (WCAG):** Gradação das diretrizes de acessibilidade divididas em A (mínimo), AA (padrão de mercado exigido por lei) e AAA (máximo).

---

### 3. Framework de Prompts Reutilizáveis

> Copie e cole estes prompts no seu NotebookLM para realizar consultas rápidas e precisas:

* **Para Code Review e Desenvolvimento:**
  > *"Atue como um especialista em acessibilidade digital. Analise o seguinte requisito [inserir requisito] com base no eMAG e na WCAG 2.1 AA e crie um checklist técnico de desenvolvimento."*

* **Para Compliance Legal:**
  > *"Com base estritamente na Lei 13.146/2015 e no Decreto 5.296/2004, quais são os requisitos obrigatórios para disponibilização de conteúdos digitais em portais do setor público e privado?"*

* **Para Design de Interfaces:**
  > *"Quais são as regras de uso de cores, contraste e tamanho de fonte recomendadas pela WCAG 2.1 para garantir navegação acessível a pessoas com daltonismo ou baixa visão?"*
