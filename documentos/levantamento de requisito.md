# Documento de Levantamento de Requisitos (DLR)

## Sistema de Gestão Escolar

### Identificação

| Campo | Informação |
|--------|------------|
| **Nome do sistema** | Sistema de Gestão Escolar |
| **Documento** | Documento de Levantamento de Requisitos (DLR) |
| **Equipe** | Murilo Passos, Ricardo Linhares |
| **Cliente** | Professor (papel de cliente) |
| **Curso / Disciplina** | Técnico em Informática — Análise de Sistemas |
| **Data** | 02/07/2026 |
| **Versão** | 1.0 |

---

# Sumário

- Histórico de versões
- 1. Introdução
  - 1.1 Objetivo do documento
  - 1.2 Escopo
  - 1.3 Definições, siglas e glossário
  - 1.4 Público-alvo
- 2. Descrição geral do sistema
- 3. Stakeholders e atores
- 4. Requisitos funcionais (RF)
- 5. Requisitos não funcionais (RNF)
- 6. Regras de negócio (RN)
- 7. Priorização (MoSCoW)
- 8. Restrições e premissas
- 9. Aprovação do cliente

---

# Histórico de Versões

| Versão | Data | Alterações |
|--------|------|------------|
| 1.0 | 02/07/2026 | Criação inicial do Documento de Levantamento de Requisitos. |

---

# 1. Introdução

## 1.1 Objetivo do Documento

Este documento registra os requisitos do **Sistema de Gestão Escolar**, servindo como base para o desenvolvimento do software e como acordo entre a equipe de desenvolvimento e o cliente.

---

## 1.2 Escopo

O sistema permitirá:

- Cadastrar alunos;
- Cadastrar professores;
- Cadastrar turmas;
- Cadastrar disciplinas;
- Registrar notas;
- Registrar frequência;
- Emitir boletins;
- Gerar relatórios.

### Fora do escopo desta versão

- Aplicativo para dispositivos móveis;
- Ensino remoto;
- Integração com plataformas externas.

---

## 1.3 Definições, Siglas e Glossário

| Termo | Definição |
|--------|-----------|
| RF | Requisito Funcional |
| RNF | Requisito Não Funcional |
| RN | Regra de Negócio |
| Professor | Responsável pelas disciplinas e lançamento de notas e frequência. |

---

## 1.4 Público-alvo

Este documento destina-se a:

- Equipe de desenvolvimento;
- Professor (cliente);
- Avaliadores;
- Secretaria;
- Direção da escola;
- Professores.

---

# 2. Descrição Geral do Sistema

O **Sistema de Gestão Escolar** foi desenvolvido para informatizar os processos administrativos e acadêmicos da instituição de ensino.

O sistema permitirá cadastrar alunos, professores, disciplinas e turmas, controlar frequência, registrar notas, emitir boletins e gerar relatórios, tornando a administração escolar mais rápida, organizada, segura e eficiente.

---

# 3. Stakeholders e Atores

| Ator / Stakeholder | Tipo | Papel / Responsabilidade |
|--------------------|------|--------------------------|
| Secretaria | Ator | Cadastrar alunos e professores. |
| Administrador | Ator | Gerenciar todo o sistema. |
| Professor | Ator | Registrar notas e frequência. |
| Aluno | Stakeholder | Consultar boletins e informações escolares. |

---

# 4. Requisitos Funcionais (RF)

| ID | Nome | Descrição | Prioridade |
|----|------|-----------|------------|
| RF01 | Cadastrar alunos | Permitir cadastrar, editar e excluir alunos. | Must |
| RF02 | Cadastrar professores | Permitir cadastrar, editar e excluir professores. | Must |
| RF03 | Cadastrar turmas | Criar e gerenciar turmas. | Must |
| RF04 | Registrar notas | Permitir que os professores registrem as notas dos alunos. | Must |
| RF05 | Registrar frequência | Controlar a frequência dos alunos. | Should |
| RF06 | Emitir boletim | Gerar boletins para consulta e impressão. | Could |

---

# 5. Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição |
|----|-----------|-----------|
| RNF01 | Segurança | O sistema deve exigir login e senha para acesso. |
| RNF02 | Desempenho | O sistema deve responder em até 3 segundos. |
| RNF03 | Usabilidade | O sistema deve possuir interface simples e intuitiva. |
| RNF04 | Compatibilidade | O sistema deve funcionar nos navegadores Chrome, Edge e Firefox. |
| RNF05 | Disponibilidade | O sistema deve permanecer disponível 24 horas por dia. |

---

# 6. Regras de Negócio (RN)

| ID | Regra de Negócio | RF Relacionado |
|----|------------------|----------------|
| RN01 | Cada aluno deverá possuir uma matrícula única. | RF01 |
| RN02 | Somente professores poderão lançar notas. | RF04 |
| RN03 | Somente professores poderão registrar frequência. | RF05 |
| RN04 | O boletim somente poderá ser emitido após o lançamento das notas. | RF06 |
| RN05 | Não será permitido cadastrar dois alunos com o mesmo CPF. | RF01 |
| RN06 | A média mínima para aprovação será 7,0. | RF04 |

---

# 7. Priorização (MoSCoW)

Os requisitos foram classificados utilizando o método **MoSCoW**, que define sua importância para o projeto.

| Categoria | Significado |
|-----------|-------------|
| **Must** | Funcionalidades indispensáveis para o funcionamento do sistema. |
| **Should** | Funcionalidades importantes, mas que podem ser implementadas posteriormente. |
| **Could** | Funcionalidades desejáveis que agregam valor ao sistema. |
| **Won't** | Funcionalidades reconhecidas, porém fora do escopo desta versão. |

### Justificativa

Os requisitos classificados como **Must** representam as funções essenciais do sistema, como cadastro de alunos, professores, turmas e registro de notas.

Os requisitos **Should** melhoram a utilização do sistema, mas sua ausência não impede seu funcionamento.

Os requisitos **Could** agregam funcionalidades complementares e poderão ser implementados em futuras versões.

---

# 8. Restrições e Premissas

## Restrições

- O sistema será desenvolvido utilizando **HTML, CSS e JavaScript**.
- Os dados serão armazenados em banco de dados.
- O sistema será executado em navegadores web.
- O projeto deverá ser entregue dentro do prazo definido pela disciplina.

## Premissas

- Todos os usuários terão acesso à internet.
- Os computadores estarão em perfeito funcionamento.
- O cliente fornecerá todas as informações necessárias.
- A equipe seguirá o cronograma definido para o projeto.

---

# 9. Aprovação do Cliente

| Campo | Informação |
|--------|------------|
| **Cliente** | Éder |
| **Função** | Professor (Cliente) |
| **Status** | ☑ Aprovado |
| **Data** | 02/07/2026 |
| **Assinatura** | __________________________ |

---

**Disciplina:** Análise de Sistemas  
**Documento:** Documento de Levantamento de Requisitos (DLR)  
**Sistema:** Sistema de Gestão Escolar