# Engenharia de Requisitos

## Parte 1 — Questões Conceituais

### 1. O que é um Requisito Funcional (RF)? Dê a definição e dois exemplos.

Um **Requisito Funcional (RF)** descreve uma funcionalidade ou serviço que o sistema deve oferecer aos usuários. Ele define **o que o sistema deve fazer**.

**Exemplos:**

- O sistema deve permitir o agendamento de consultas online.
- O sistema deve emitir comprovantes em formato PDF.

---

### 2. O que é um Requisito Não Funcional (RNF)? Explique a diferença entre desempenho, segurança e usabilidade.

Um **Requisito Não Funcional (RNF)** define características de qualidade do sistema, indicando **como ele deve funcionar**.

#### Desempenho

Estabelece requisitos de velocidade e eficiência.

**Exemplo:**

> O sistema deve responder às solicitações em até 2 segundos.

#### Segurança

Protege dados e controla acessos.

**Exemplo:**

> O sistema deve criptografar as senhas dos usuários.

#### Usabilidade

Facilita a utilização do sistema.

**Exemplo:**

> O sistema deve permitir concluir um cadastro em até cinco etapas.

---

### 3. O que é uma Regra de Negócio?

Uma **Regra de Negócio (RN)** é uma norma ou política da organização que determina como determinadas operações devem ocorrer.

Ela não é uma funcionalidade do sistema, mas deve ser documentada porque influencia seu comportamento e garante que os processos da empresa sejam respeitados.

---

### 4. Por que os requisitos devem ser numerados e escritos no padrão "O sistema deve..."?

A numeração facilita o controle, a organização e a rastreabilidade dos requisitos.

O padrão **"O sistema deve..."** deixa claro o comportamento esperado do sistema.

Requisitos vagos geram interpretações diferentes, aumentando o risco de erros, retrabalho e conflitos entre cliente e equipe.

---

### 5. O que significa validar requisitos com o cliente?

Validar requisitos significa confirmar com o cliente que todas as necessidades foram compreendidas corretamente.

Essa validação deve ocorrer antes do desenvolvimento para evitar alterações posteriores, reduzir custos e garantir que o sistema atenda às expectativas.

---

### 6. Reflexão

A frase:

> **"Quero que o sistema seja seguro e rápido."**

não é um requisito válido porque é subjetiva e não pode ser medida.

O analista deve transformá-la em requisitos objetivos, por exemplo:

- O sistema deve carregar cada página em até 2 segundos.
- O sistema deve utilizar autenticação por senha criptografada.
- O sistema deve bloquear o acesso após cinco tentativas de login incorretas.

---

# Parte 2 — Classificação

| Item | Classificação | Justificativa |
|------|---------------|---------------|
| 1 | RF | Descreve uma funcionalidade do sistema. |
| 2 | RNF | Define compatibilidade com dispositivos móveis. |
| 3 | RN | É uma política da empresa para vendas. |
| 4 | RF | Especifica a geração de um relatório. |
| 5 | RNF | Define um requisito de segurança para senhas. |
| 6 | RN | É uma regra da empresa sobre produtos vencidos. |
| 7 | RNF | Define desempenho do sistema. |
| 8 | RF | Descreve uma funcionalidade de cancelamento. |
| 9 | RN | Estabelece uma regra para concessão de descontos. |
| 10 | RNF | Define uma característica de confiabilidade do sistema. |

---

# Parte 3 — Avaliação de Qualidade

| Requisito original | Problema identificado | Requisito corrigido |
|--------------------|-----------------------|---------------------|
| O sistema deve ser rápido. | Vago e não mensurável. | O sistema deve responder às solicitações em até 2 segundos. |
| O sistema deve ter segurança. | Não especifica quais mecanismos de segurança. | O sistema deve criptografar as senhas e bloquear o acesso após cinco tentativas inválidas. |
| O sistema deve permitir cadastrar e editar e deletar e buscar clientes. | Contém várias funcionalidades em um único requisito. | RF-01: O sistema deve cadastrar clientes.<br>RF-02: O sistema deve editar clientes.<br>RF-03: O sistema deve excluir clientes.<br>RF-04: O sistema deve consultar clientes. |
| O sistema deve ser amigável. | Termo subjetivo. | O sistema deve permitir que as principais funções sejam acessadas em até três cliques. |
| O sistema deve ter um bom relatório. | "Bom" é subjetivo. | O sistema deve emitir relatório mensal contendo vendas, faturamento e quantidade de produtos vendidos. |

---

# Parte 4 — Sistema de Biblioteca

## Requisitos Funcionais

| Código | Requisito Funcional | Prioridade |
|--------|----------------------|------------|
| RF-01 | O sistema deve cadastrar alunos. | Alta |
| RF-02 | O sistema deve cadastrar livros. | Alta |
| RF-03 | O sistema deve registrar empréstimos. | Alta |
| RF-04 | O sistema deve registrar devoluções. | Alta |
| RF-05 | O sistema deve calcular multas por atraso. | Alta |
| RF-06 | O sistema deve permitir renovar empréstimos. | Média |
| RF-07 | O sistema deve consultar a disponibilidade dos livros. | Média |
| RF-08 | O sistema deve emitir relatórios de empréstimos e multas. | Média |

---

## Requisitos Não Funcionais

| Código | Requisito |
|--------|-----------|
| RNF-01 | O sistema deve responder às consultas em até 2 segundos. *(Desempenho)* |
| RNF-02 | O sistema deve criptografar as senhas dos usuários. *(Segurança)* |
| RNF-03 | O sistema deve funcionar nos principais navegadores atuais. *(Compatibilidade)* |
| RNF-04 | O sistema deve permitir acesso às funções principais em até três cliques. *(Usabilidade)* |
| RNF-05 | O sistema deve realizar backup automático diariamente. *(Confiabilidade)* |

---

## Regras de Negócio

| Código | Regra |
|--------|--------|
| RN-01 | Cada aluno pode possuir no máximo cinco livros emprestados. |
| RN-02 | O prazo de empréstimo é de 15 dias. |
| RN-03 | Atrasos geram multa diária por livro. |
| RN-04 | Alunos com multas pendentes não podem realizar novos empréstimos. |
| RN-05 | Livros já emprestados não podem ser emprestados novamente até a devolução. |

---

# Parte 5 — Academia de Ginástica

## Requisitos Funcionais

| Código | Requisito | Prioridade |
|--------|-----------|------------|
| RF-01 | O sistema deve cadastrar alunos. | Alta |
| RF-02 | O sistema deve cadastrar planos de matrícula. | Alta |
| RF-03 | O sistema deve registrar pagamentos. | Alta |
| RF-04 | O sistema deve controlar a entrada e saída dos alunos. | Alta |
| RF-05 | O sistema deve permitir o agendamento de aulas coletivas. | Alta |
| RF-06 | O sistema deve emitir relatórios de inadimplência, frequência e receita mensal. | Média |

---

## Requisitos Não Funcionais

| Código | Requisito |
|--------|-----------|
| RNF-01 | O sistema deve responder em até 2 segundos. *(Desempenho)* |
| RNF-02 | O sistema deve criptografar todas as senhas. *(Segurança)* |
| RNF-03 | O sistema deve estar disponível 99% do tempo. *(Disponibilidade)* |
| RNF-04 | O sistema deve possuir interface intuitiva para uso pelos funcionários. *(Usabilidade)* |

---

## Regras de Negócio

| Código | Regra |
|--------|--------|
| RN-01 | Apenas alunos com pagamento em dia podem acessar a academia. |
| RN-02 | Cada aula coletiva possui um limite máximo de participantes. |
| RN-03 | Um aluno não pode reservar duas aulas no mesmo horário. |
| RN-04 | O plano anual possui validade de 12 meses. |
| RN-05 | O cancelamento de uma reserva deve ocorrer com pelo menos duas horas de antecedência. |

---

# Parte 6 — Questão Dissertativa

A frase:

> **"O sistema deve ser seguro e funcionar bem."**

não é uma exigência adequada, pois utiliza palavras subjetivas e impossíveis de mensurar. Não se sabe exatamente o que significa considerar um sistema "seguro" ou "funcionando bem", permitindo diferentes interpretações tanto pelo cliente quanto pela equipe de desenvolvimento.

Essas exigências poderiam ser especificadas da seguinte forma:

- **RNF-01:** O sistema deve criptografar todas as senhas utilizando um algoritmo seguro.
- **RNF-02:** O sistema deve atender às requisições dos usuários em no máximo 2 segundos.
- **RF-01:** O sistema deve bloquear o acesso ao usuário após cinco tentativas consecutivas de senha incorreta.

Esses requisitos são claros, objetivos, mensuráveis e verificáveis.

Quando os requisitos são mal elaborados, existe o risco de o sistema ser desenvolvido de forma diferente da esperada pelo cliente. Além disso, torna-se difícil validar o sistema durante os testes, gerando retrabalho, aumento de custos, atrasos no projeto e conflitos entre cliente e equipe de desenvolvimento.