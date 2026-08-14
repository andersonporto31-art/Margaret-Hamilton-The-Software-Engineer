# 🚀 Margaret Hamilton: The Software Engineer

## 📌 Contexto e Objetivos

A escolha deste tema vai muito além de cumprir um requisito do desafio da DIO. Como estudante e entusiasta de Engenharia de Software, tenho um interesse profundo em compreender as origens e os fundamentos da disciplina que escolhi para a minha carreira. 

Margaret Hamilton não apenas cunhou o termo **"Engenharia de Software"** enquanto liderava a equipe responsável pelo código do Apollo Guidance Computer (AGC) na NASA, mas também estabeleceu os pilares de tolerância a falhas e arquitetura resiliente. 

Este projeto nasce da minha intenção de estruturar uma **base de estudos pessoal e contínua**, utilizando o **NotebookLM** como um assistente de inteligência artificial para organizar, sintetizar e consultar um acervo denso de conhecimento sobre o tema.

🔗 **Acesse o Caderno Temático no NotebookLM:** [Clique aqui para visualizar meu caderno no NotebookLM](https://notebook.google.com/notebook/aefc0fab-81a8-4299-a3c7-46f8a2158751/preview)

### Objetivos de Estudo:
* **Aprofundamento Histórico e Técnico:** Compreender como os desafios enfrentados pela equipe da Apollo 11 moldaram as boas práticas de desenvolvimento de software modernas.
* **Criação de uma Base de Consulta:** Organizar 21 fontes de alto valor técnico em um caderno temático no NotebookLM para apoiar meus estudos futuros.
* **Domínio de Aprendizagem Ativa com IA:** Utilizar Engenharia de Prompts para extrair análises críticas e resumos estruturados diretamente de documentos históricos e acadêmicos.
* **Construção de Portfólio:** Documentar meu raciocínio técnico e curadoria de conhecimento em um repositório público no GitHub.

---

## 📚 Curadoria de Fontes (21 Fontes Carregadas)

O caderno temático no NotebookLM foi alimentado com uma base de **21 fontes abertas**, incluindo documentos históricos da NASA, artigos acadêmicos do MIT, biografias e entrevistas técnicas.

### Principais Fontes Selecionadas:
1. **NASA Technical Reports (Apollo 11 Flight Software Documentation)** — Especificações técnicas originais do AGC (Apollo Guidance Computer).
2. **MIT Computer Science and Artificial Intelligence Laboratory (CSAIL) Archives** — Registros históricos da atuação de Margaret Hamilton.
3. **Artigo Acadêmico: "Universal Systems Language (USL) and Development Before the Fact"** — Publicação de Hamilton sobre prevenção de erros em sistemas.
4. **IEEE Computer Society History Series** — Análises sobre como o software salvou o pouso da Apollo 11 em 1969.
5. **Entrevistas e Registros de Arquivo da NASA/Smithsonian** — Declarações de Hamilton sobre a criação do termo "Engenharia de Software".
*(E mais 16 artigos, relatórios técnicos e documentos de apoio reunidos no acervo do NotebookLM).*

---

## 🛠️ Engenharia de Prompts & "Cicatrizes" (Troubleshooting)

Nesta seção estão registrados os testes de prompts aplicados às 21 fontes no NotebookLM, demonstrando como a evolução das perguntas ajudou a extrair o contexto histórico e a profundidade técnica do acervo.

---

### 🧪 Teste 1: A Criação do Termo e o Valor do Software vs. Hardware

* **Prompt Inicial (1ª Tentativa):**
  > *"Como a Margaret Hamilton inventou a Engenharia de Software?"*
  * **Resultado / Dificuldade:** A resposta foi genérica. Ela não refletiu bem o contraste da época em que a palavra "engenharia" só era respeitada quando aplicada ao *hardware*.

* **Prompt Refinado (2ª Tentativa):**
  > *"Com base nas fontes fornecidas, explique por que Margaret Hamilton decidiu usar o termo 'Engenharia de Software', qual foi a reação inicial da comunidade científica da época e de que forma o sucesso da missão Apollo 11 validou esse termo."*

#### 💡 Análise do Resultado (Reflexão Prática):
A refatoração do prompt trouxe à tona o ponto central: na década de 1960, o software não tinha o devido valor e era visto apenas como um subproduto do hardware. A comunidade do MIT/NASA reagiu com ceticismo e deboche. Margaret adotou o termo justamente para exigir o mesmo rigor, padrões e legitimidade das engenharias tradicionais, o que foi validado de forma definitiva no sucesso da Apollo 11.

---

### 🧪 Teste 2: Arquitetura Técnica e os Alarmes 1201/1202 na Apollo 11

* **Prompt Inicial (1ª Tentativa):**
  > *"O que o código da Margaret fez na Apollo 11?"*
  * **Resultado / Dificuldade:** A IA deu um resumo muito superficial, dizendo apenas que o software salvou a missão, sem explicar o funcionamento científico do sistema.

* **Prompt Refinado (2ª Tentativa):**
  > *"Analise o acervo e detalhe como o sistema de escalonamento por prioridades (asynchronous executive) lidou com os alarmes 1201 e 1202 durante o pouso do módulo lunar. Quais tarefas o software priorizou e quais ele descartou em tempo real?"*

#### 💡 Análise do Resultado (Reflexão Prática):
Ao refinar a pergunta com termos técnicos específicos, a resposta foi extremamente detalhada no sentido científico. O modelo explicou como o *Asynchronous Executive* detectou o excesso de ciclos de CPU causados pelos dados do radar de restauração (que estava ligado por engano). Em vez de travar o computador, o software descartou essas tarefas de baixa prioridade e priorizou exclusivamente as rotinas críticas do motor e de orientação para o pouso seguro na Lua.

---

### 🧱 Aprendizados e Troubleshooting nas 21 Fontes:
* **Precisão nos Termos Técnicos:** Perguntas simples geravam resumos populares. Incluir termos técnicos como *"escalonamento por prioridades"* e *"alarmes 1201/1202"* fez a IA resgatar as partes mais densas dos documentos da NASA e do MIT.
* **Filtro de Contexto com 21 Fontes:** Com muitas fontes carregadas no NotebookLM, especificar exatamente o evento do pouso da Apollo 11 evitou que a IA misturasse conceitos da NASA com os trabalhos posteriores de Margaret Hamilton (como a linguagem USL).

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumos Estruturados

* **A Mãe da Engenharia de Software:** Hamilton transformou a programação de um trabalho empírico em uma ciência formal de controle preventivo.
* **Arquitetura Resiliente:** A tolerância a falhas demonstrada na Apollo 11 serve de base até hoje para o desenvolvimento de sistemas de missão crítica de alta disponibilidade.
* **Prevenção vs. Depuração:** A filosofia de Hamilton foca na prevenção intrínseca de falhas (*Development Before the Fact*), reduzindo a dependência de testes tardios para correção de bugs.

### 2. Glossário de Conceitos

| Termo | Definição |
| :--- | :--- |
| **Apollo Guidance Computer (AGC)** | O computador de bordo do módulo lunar, pioneiro no uso de circuitos integrados. |
| **Priority Scheduling** | Mecanismo que permite ao sistema operacional interromper tarefas secundárias para focar nas vitais em momentos de pico. |
| **Asynchronous Executive** | Estrutura de software que permitia a execução de tarefas sem dependência linear rígida de tempo. |
| **1201 / 1202 Program Alarms** | Alarmes acionados na Apollo 11 indicando sobrecarga de CPU; o software tratou os alarmes com sucesso sem abortar a missão. |
| **Development Before the Fact (DBTF)** | Paradigma focado na prevenção e eliminação de erros na fase de especificação do sistema. |

### 3. Prompts Reutilizáveis para Estudos Futuros

* 🔍 **Para Análise de Arquitetura de Software:**  
  > *"Atue como um Arquiteto de Software Sênior. Com base no material de Margaret Hamilton, extraia 3 lições sobre engenharia de software resiliente que podem ser aplicadas hoje em microsserviços."*

* 🐛 **Para Análise de Erros e Testes:**  
  > *"Explique o processo de simulação e testes de software rigorosos adotados pela equipe do MIT antes de enviar o código para a NASA."*

* 💡 **Para Revisão Acadêmica:**  
  > *"Gere um questionário de 5 perguntas com gabarito comentado sobre as contribuições de Margaret Hamilton para a ciência da computação."*

---

## 📌 Como Replicar este Projeto
1. Acesse o meu caderno no [NotebookLM](https://notebook.google.com/notebook/aefc0fab-81a8-4299-a3c7-46f8a2158751/preview).
2. Explore as 21 fontes carregadas sobre Margaret Hamilton e a NASA.
3. Utilize a lista de **Prompts Reutilizáveis** deste guia para explorar o material e aprofundar seus conhecimentos!
