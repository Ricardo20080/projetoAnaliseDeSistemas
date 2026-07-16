# Roteiro e Modelo — Casos de Uso

## Sistema de Gestão Escolar

**Curso:** Técnico em Informática – Análise de Sistemas  
**Aula:** 4 – Casos de Uso  
**Carga horária:** 4 horas  
**Cliente:** Professor

---

# Onde isto se encaixa

Os casos de uso traduzem os requisitos do Documento de Levantamento de Requisitos (DLR) em uma visão de quem utiliza o sistema e quais funcionalidades ele executa. Eles fazem a ligação entre o levantamento de requisitos (Aula 3) e a prototipação das telas (Aula 5).

Todos os grupos trabalham com o mesmo Sistema de Gestão Escolar, porém cada grupo desenvolve sua própria modelagem e entrega seu protótipo navegável.

---

# Sumário

1. Objetivo
2. Conceitos essenciais
3. Do DLR ao Caso de Uso
4. Processo (Passo a Passo)
5. Boas práticas e erros comuns
6. Entrega do diagrama
7. Modelo de ficha de Caso de Uso
8. Checklist de qualidade

---

# 1. Objetivo

Modelar o Sistema de Gestão Escolar por meio de Casos de Uso, identificando:

- Atores;
- Funcionalidades do sistema;
- Diagrama de Casos de Uso;
- Casos de uso centrais detalhados.

O resultado servirá como base para a prototipação das telas.

---

# 2. Conceitos Essenciais

| Conceito | Descrição |
|----------|-----------|
| **Ator** | Pessoa, sistema ou dispositivo externo que interage com o sistema. Pode ser primário (inicia a interação) ou secundário (apoia). |
| **Caso de Uso** | Funcionalidade completa que entrega valor ao usuário. Deve ser nomeada com verbo no infinitivo + objeto. Ex.: *Cadastrar disciplina*. |
| **Associação** | Ligação entre um ator e um caso de uso. |
| **«include»** | Relação obrigatória entre casos de uso. Um caso sempre executa outro. |
| **«extend»** | Relação opcional ou condicional que estende outro caso de uso. |
| **Fronteira do Sistema** | Retângulo que delimita o sistema, separando atores (externos) dos casos de uso (internos). |

---

# 3. Do DLR ao Caso de Uso

Os casos de uso são derivados diretamente do Documento de Levantamento de Requisitos (DLR).

## Correspondência

| Origem no DLR | Transforma-se em |
|---------------|------------------|
| Stakeholders | Atores |
| Requisitos Funcionais | Casos de Uso |
| Regras de Negócio | Fluxos, «include» e «extend» |

### Exemplo

| Requisito Funcional | Caso de Uso | Observação |
|---------------------|-------------|------------|
| RF-02 | Cadastrar professor | Ator: Coordenador |
| RF-04 | Gerar cronograma | «include» Validar conflito de professor |

---

# 4. Processo — Passo a Passo

| Tempo | Atividade | Etapa |
|-------|-----------|-------|
| 50 min | Teoria sobre Casos de Uso | — |
| 50 min | Identificar atores e casos de uso | Etapas 1 e 2 |
| 60 min | Construção do Diagrama | Etapa 3 |
| 15 min | Intervalo | — |
| 50 min | Descrição dos Casos de Uso | Etapa 4 |
| 25 min | Validação com o cliente | Etapa 5 |

---

## Etapa 1 — Identificar os Atores

Responder às perguntas:

- Quem utiliza o sistema?
- Quem inicia cada ação?
- Existe outro sistema envolvido?

Classificar os atores em:

- Primários
- Secundários

---

## Etapa 2 — Identificar os Casos de Uso

Para cada requisito funcional do DLR:

- Criar um Caso de Uso.
- Nomear utilizando verbo + objeto.
- Agrupar funcionalidades semelhantes.

---

## Etapa 3 — Construir o Diagrama

O diagrama deve conter:

- Fronteira do sistema;
- Todos os atores;
- Casos de uso;
- Associações;
- Relações **«include»**;
- Relações **«extend»**.

---

## Etapa 4 — Detalhar Casos de Uso

Escolher os dois ou três casos mais importantes e preencher a ficha contendo:

- Fluxo principal;
- Fluxos alternativos;
- Exceções;
- Regras de negócio;
- Requisitos atendidos.

---

## Etapa 5 — Validar com o Cliente

Apresentar o diagrama ao professor para confirmar se atende às necessidades do sistema.

Caso necessário, realizar ajustes.

---

# 5. Boas Práticas e Erros Comuns

| Faça | Evite |
|------|-------|
| Nomear utilizando verbo + objeto. | Utilizar nomes de telas. |
| Modelar funcionalidades completas. | Modelar cada clique como um caso de uso. |
| Utilizar "Manter X" quando envolver CRUD completo. | Criar muitos casos pequenos sem necessidade. |
| Utilizar «include» quando obrigatório. | Confundir «include» com «extend». |
| Utilizar «extend» para funcionalidades opcionais. | Colocar telas dentro do diagrama. |

---

# 6. Entrega do Diagrama

O diagrama poderá ser desenvolvido em:

- Draw.io (diagrams.net)
- Astah
- Lucidchart
- StarUML

Deve conter:

- Fronteira do Sistema;
- Todos os atores;
- Todos os Casos de Uso;
- Associações;
- Relações **«include»**;
- Relações **«extend»**.

---

# 7. Modelo — Ficha de Caso de Uso

## Identificador e Nome

**Gerar Cronograma**

### Descrição

Permite ao coordenador gerar automaticamente o cronograma de aulas da escola.

### Ator(es)

- Coordenador

### Pré-condições

- Professores cadastrados;
- Turmas cadastradas;
- Disciplinas cadastradas;
- Horários cadastrados.

---

## Fluxo Principal

1. O sistema solicita os parâmetros do cronograma.
2. O coordenador informa o período e as turmas.
3. O sistema valida conflitos de horários.
4. O sistema gera o cronograma.
5. O sistema exibe o cronograma.

---

## Fluxos Alternativos

- O coordenador pode gerar o cronograma apenas para uma turma.
- O sistema pode salvar o cronograma sem publicá-lo.

---

## Exceções

- Professor com conflito de horário.
- Horário indisponível.
- Dados obrigatórios não informados.

---

## Pós-condições

O cronograma fica salvo e disponível para consulta.

---

## Regras de Negócio

- Um professor não pode possuir duas aulas no mesmo horário.

---

## Requisitos Atendidos

- RF — Gerar cronograma.

---

# 8. Checklist de Qualidade

| Item | Status |
|------|--------|
| Todo ator possui pelo menos um Caso de Uso? | ✅ Sim |
| Todos os RF do DLR estão representados? | ✅ Sim |
| Os Casos de Uso utilizam verbo + objeto? | ✅ Sim |
| «include» e «extend» foram utilizados corretamente? | ✅ Sim |
| Os Casos de Uso centrais possuem ficha completa? | ✅ Sim |
| As fichas indicam RF e RN atendidos? | ✅ Sim |
| O diagrama foi validado com o professor? | ⏳ Pendente de avaliação |

---

# Disciplina

**Análise de Sistemas**

**Tema:** Casos de Uso – Sistema de Gestão Escolar