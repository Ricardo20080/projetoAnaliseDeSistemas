# 🎓 Sistema de Gestão Escolar

> Projeto desenvolvido para a disciplina de **Análise de Sistemas** do curso **Técnico em Informática**, contendo toda a documentação de levantamento de requisitos do Sistema de Gestão Escolar.

---

# 📑 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Objetivo](#-objetivo)
- [Escopo](#-escopo)
- [Público-alvo](#-público-alvo)
- [Descrição Geral](#-descrição-geral)
- [Stakeholders e Atores](#-stakeholders-e-atores)
- [Requisitos Funcionais](#-requisitos-funcionais-rf)
- [Requisitos Não Funcionais](#-requisitos-não-funcionais-rnf)
- [Regras de Negócio](#-regras-de-negócio-rn)
- [Priorização (MoSCoW)](#-priorização-moscow)
- [Restrições e Premissas](#-restrições-e-premissas)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Equipe](#-equipe)
- [Cliente](#-cliente)

---

# 📖 Sobre o Projeto

O **Sistema de Gestão Escolar** foi idealizado para informatizar os processos administrativos e acadêmicos de uma instituição de ensino.

O sistema permitirá o gerenciamento de alunos, professores, turmas, disciplinas, notas e frequência, além da emissão de boletins e relatórios, proporcionando maior organização, segurança e agilidade para toda a escola.

---

# 🎯 Objetivo

O objetivo deste documento é registrar todos os requisitos do sistema, servindo como base para o desenvolvimento do software e como acordo entre a equipe de desenvolvimento e o cliente.

---

# 📚 Escopo

O sistema contempla os seguintes módulos:

- Cadastro de alunos;
- Cadastro de professores;
- Cadastro de turmas;
- Cadastro de disciplinas;
- Registro de notas;
- Registro de frequência;
- Emissão de boletins;
- Geração de relatórios.

### Fora do escopo

- Aplicativo Mobile;
- Ensino remoto;
- Integração com plataformas externas.

---

# 👥 Público-alvo

O sistema é destinado para:

- Secretaria Escolar
- Professores
- Administradores
- Direção
- Alunos

---

# 🏫 Descrição Geral

O Sistema de Gestão Escolar foi desenvolvido para automatizar o gerenciamento acadêmico e administrativo da escola.

Entre suas principais funcionalidades estão:

- Cadastro de alunos;
- Cadastro de professores;
- Cadastro de turmas;
- Cadastro de disciplinas;
- Controle de frequência;
- Registro de notas;
- Emissão de boletins;
- Geração de relatórios administrativos.

---

# 👨‍💼 Stakeholders e Atores

| Nome | Tipo | Responsabilidade |
|------|------|------------------|
| Secretaria | Ator | Cadastro de alunos e professores |
| Administrador | Ator | Gerenciar todo o sistema |
| Professor | Ator | Registrar notas e frequência |
| Aluno | Stakeholder | Consultar boletins |

---

# ⚙️ Requisitos Funcionais (RF)

| Código | Requisito | Prioridade |
|---------|-----------|------------|
| RF01 | Cadastrar alunos | Must |
| RF02 | Cadastrar professores | Must |
| RF03 | Cadastrar turmas | Must |
| RF04 | Registrar notas | Must |
| RF05 | Registrar frequência | Should |
| RF06 | Emitir boletins | Could |

### Descrição

### RF01

O sistema deve permitir cadastrar, editar e excluir alunos.

### RF02

O sistema deve permitir cadastrar, editar e excluir professores.

### RF03

O sistema deve criar e gerenciar turmas.

### RF04

O sistema deve permitir aos professores registrar notas.

### RF05

O sistema deve controlar a frequência dos alunos.

### RF06

O sistema deve gerar boletins para consulta e impressão.

---

# 🔒 Requisitos Não Funcionais (RNF)

| Código | Categoria | Descrição |
|---------|-----------|-----------|
| RNF01 | Segurança | Login e senha obrigatórios |
| RNF02 | Desempenho | Tempo máximo de resposta de 3 segundos |
| RNF03 | Usabilidade | Interface simples e intuitiva |
| RNF04 | Compatibilidade | Chrome, Edge e Firefox |
| RNF05 | Disponibilidade | Sistema disponível 24 horas |

---

# 📋 Regras de Negócio (RN)

| Código | Regra |
|---------|--------|
| RN01 | Cada aluno possui matrícula única. |
| RN02 | Apenas professores podem lançar notas. |
| RN03 | Apenas professores podem registrar frequência. |
| RN04 | O boletim só pode ser emitido após o lançamento das notas. |
| RN05 | Não será permitido CPF duplicado. |
| RN06 | A média mínima para aprovação será 7,0. |

---

# ⭐ Priorização (MoSCoW)

## Must

Funcionalidades essenciais para o funcionamento do sistema.

- Cadastro de alunos;
- Cadastro de professores;
- Cadastro de turmas;
- Registro de notas.

## Should

Funcionalidades importantes.

- Registro de frequência.

## Could

Funcionalidades desejáveis.

- Emissão de boletins.

## Won't

Funcionalidades que ficarão para futuras versões.

- Aplicativo Mobile;
- Ensino remoto;
- Integrações externas.

---

# 📌 Restrições e Premissas

## Restrições

- Desenvolvimento utilizando HTML, CSS e JavaScript;
- Execução em navegadores Web;
- Banco de dados para armazenamento das informações;
- Desenvolvimento dentro do prazo da disciplina.

## Premissas

- Todos os usuários possuem acesso à internet;
- Os computadores estarão funcionando corretamente;
- O cliente fornecerá todas as informações necessárias;
- A equipe seguirá o cronograma definido.

---

# 💻 Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript
- Git
- GitHub
- Draw.io
- UML
- Markdown

---

# 👨‍👩‍👦 Equipe

| Integrantes |
|-------------|
| Murilo Passos |
| Ricardo Linhares |

---

# 👨‍🏫 Cliente

Professor **Éder**

---

# 📄 Documento

- **Documento:** Documento de Levantamento de Requisitos (DLR)
- **Versão:** 1.0
- **Data:** 02/07/2026

---

# 📜 Licença

Projeto desenvolvido exclusivamente para fins acadêmicos na disciplina de **Análise de Sistemas** do curso **Técnico em Informática**.