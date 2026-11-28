# 🧠 Engenharia de Prompts e IA na Escola: da Pergunta à Decisão Docente

Repositório da jornada prática realizada na disciplina de **Inteligência Artificial** do curso de **Licenciatura em Computação** (Centro Universitário Claretiano — 2026), sob orientação da Profa. Ana Paula Marcheti.

## 📂 Documentos Disponíveis nesta Pasta

Os dois relatórios completos em PDF (formatados segundo as normas da ABNT) estão disponíveis diretamente neste diretório:

| Etapa | Arquivo | Foco Principal |
| :--- | :--- | :--- |
| **Portfólio 1** | [`portifolio1.pdf`](./portifolio1.pdf) | **Concepção e Modelagem:** formulação da hipótese pedagógica, desenho da situação de ensino e engenharia progressiva dos três *prompts* (A, B e C). |
| **Portfólio 2** | [`portifolio2git.pdf`](./portifolio2git.pdf) | **Execução em Campo e Análise Crítica:** aplicação presencial na escola, comparação técnica e pedagógica das respostas, escuta da coordenação, dilemas éticos (LGPD) e cinco princípios para a prática docente. |

---

## 🎯 Visão Geral do Projeto
Este projeto investiga como a **Engenharia de Prompts** transforma a utilidade pedagógica de um Modelo de Linguagem (LLM) no planejamento de aulas de programação, confrontando as respostas geradas pela Inteligência Artificial com a realidade concreta de uma escola pública da Educação Básica.

* **Público-alvo da situação de ensino:** Estudantes do 6.º ano do Ensino Fundamental (10 a 11 anos) moradores da região do bairro Jardim Roberto, em Osasco-SP.
* **Perfil da turma:** Turma heterogênea, marcada por defasagem no letramento digital e presença de estudantes com Necessidades Educacionais Especiais (NEE).
* **Conteúdo técnico:** Introdução à lógica de programação no **Scratch** (laços de repetição e estruturas condicionais).

---

## 📘 Parte 1 — Portfólio 1: Modelagem e Evolução dos Prompts
Nesta primeira etapa, o foco foi estruturar a hipótese de que a especificidade da entrada determina a adequação pedagógica da saída da IA, evoluindo o comando em três níveis de complexidade:

### ❌ Prompt A (Genérico)
> *"Crie uma aula de programação em Scratch sobre comandos condicionais e laços."*

* **Diagnóstico:** Gera um roteiro padronizado (minijogo *"Pegue a Estrela"* com plano cartesiano e variáveis), tecnicamente correto, mas descontextualizado para o 6.º ano da rede pública e excludente para alunos sem familiaridade com computadores.

### ⚠️ Prompt B (Contextualizado)
> Incorporação da faixa etária (10 a 11 anos), do contexto territorial do Jardim Roberto (Osasco-SP), da defasagem no letramento digital e da presença de estudantes com NEE.

* **Diagnóstico:** Produz o projeto *"Caminho no Jardim Roberto"* com trilha desplugada opcional e projetos-esqueleto, mas apresenta duração incompatível com uma aula padrão (60 a 90 minutos) e poucas instruções práticas para a mediação docente.

### ✅ Prompt C (Contextualizado + Critérios e Limites Estritos)
O comando definitivo foi estruturado como uma instrução completa com critérios didáticos e restrições técnicas explícitas:
1. **Diferenciação e Letramento Digital:** Exigência de guia visual passo a passo focado no manuseio básico do computador e da interface do Scratch.
2. **Localização e Repertório Cultural:** Conexão da lógica de programação com a vivência local e referências da cultura *pop* juvenil adequadas à faixa etária, acompanhadas de uma seção explicativa para o docente.
3. **Limites Técnicos:** Uso estrito da nomenclatura oficial dos blocos do Scratch (`repita`, `para sempre`, `se... então`), vedando pseudocódigo, algoritmos complexos ou linguagens textuais.

---

## 🏫 Parte 2 — Portfólio 2: Execução em Ambiente Escolar e Análise Crítica
Na segunda etapa, os três *prompts* foram executados presencialmente no **Google Gemini** (interface web pública, sem autenticação) e analisados em conjunto com a **Coordenação Pedagógica** da **Escola Estadual Dr. Américo Marco Antônio** (bairro Pestana, Osasco-SP), em **26 de novembro de 2026**.

### 📊 Síntese Comparativa das Respostas

| Critério | Prompt A (Genérico) | Prompt B (Contextualizado) | Prompt C (Contextualizado + Critérios) |
| :--- | :--- | :--- | :--- |
| **Clareza** | Comandos vagos; a IA define o escopo. | Ganha nitidez contextual, mas mantém amplitude na execução. | Elimina ambiguidades ao explicitar critérios e limites. |
| **Adequação ao público** | Inferiu público genérico (8–9 anos). | Considera o contexto local e a heterogeneidade. | Atende plenamente ao perfil real da turma. |
| **Precisão / Coerência** | Coerente tecnicamente, mas abstrato. | Boa coerência entre território e trilhas inclusivas. | Equilíbrio entre rigor técnico e pertinência pedagógica. |
| **Utilidade pedagógica** | Apenas ponto de partida conceitual. | Base aproveitável, mas exige detalhamento docente. | Roteiro estruturado e seguro, demandando ajuste fino de ritmo. |
| **Revisão docente** | Alta intervenção necessária. | Exige adequação de carga horária (aulas geminadas). | Indispensável para calibrar carga cognitiva e infraestrutura. |

### 🔍 Principais Achados da Vivência Escolar
* **Completude textual ≠ aplicabilidade imediata:** Mesmo no Prompt C, concentrar eventos, laços e condicionais em uma única aula de 50 minutos gera sobrecarga cognitiva para turmas com defasagem digital, exigindo fracionamento em dois encontros ou aulas geminadas.
* **Lacunas informacionais da IA:** O modelo desconhece a realidade material e relacional da escola — número efetivo de máquinas operacionais no laboratório, estabilidade da internet, tempo líquido da aula após deslocamentos, fluência leitora dos estudantes e vínculos afetivos da turma.
* **Ética e LGPD:** A personalização pedagógica via IA nunca deve expor dados pessoais identificáveis ou laudos individuais de estudantes, operando sempre por meio de anonimização e descrição funcional das necessidades da turma.

### 🧭 Cinco Princípios para o Uso Responsável da IA na Docência
1. **Curadoria técnica e verificação rigorosa antes da sala de aula:** validar previamente os blocos do Scratch e conceitos computacionais para evitar erros técnicos disfarçados de explicações convincentes.
2. **Uso da IA como ponte para repertórios culturais juvenis:** aproveitar a ferramenta para sugerir analogias conectadas ao universo dos estudantes e estruturar rascunhos em temas novos, sempre filtrados pelo olhar didático.
3. **Primazia do diagnóstico singular da turma:** substituir recomendações genéricas da IA por adaptações reais às necessidades cognitivas, sensoriais e de letramento digital de cada estudante.
4. **Adequação prévia à infraestrutura e ao tempo escolar:** confrontar o plano gerado com as máquinas disponíveis, a conectividade do laboratório e o tempo líquido da aula.
5. **Preservação da mediação humana como dimensão insubstituível:** manter o vínculo afetivo, a leitura do contexto vivo e a responsabilidade ética (incluindo conformidade com a LGPD) sob comando exclusivo do professor.

---

## 💡 Conclusão Geral
Enquanto o **Portfólio 1** demonstrou que o controle estrito de parâmetros e restrições transforma o LLM em um gerador de roteiros pedagogicamente alinhados, o **Portfólio 2** evidenciou que a tecnologia atua exclusivamente como suporte operacional. A curadoria crítica, o ajuste à realidade física da escola e a mediação humana em sala de aula permanecem responsabilidades e atributos intransferíveis do professor.
