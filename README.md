# 🛡️ DIO Agent — Cybersecurity Specialization

Especialização do **DIO Agent** voltada à análise de vulnerabilidades e segurança de aplicações (AppSec), transformando o agente em um mentor de cibersegurança capaz de identificar falhas, avaliar riscos e orientar correções de maneira didática e estruturada.

## 🎯 Objetivo do Projeto

O objetivo deste projeto é expandir as capacidades do DIO Agent por meio de arquivos de instrução, conhecimento e especialização, sem necessidade de treinar um novo modelo de inteligência artificial.

A proposta é fazer com que o agente atue como um profissional de segurança, compreendendo o contexto antes de sugerir ações, identificando vulnerabilidades e explicando seus possíveis impactos.

## 🚀 Funcionalidades

- Análise de vulnerabilidades em códigos e aplicações.
- Identificação de possíveis falhas de segurança.
- Avaliação de impacto, probabilidade e severidade.
- Análise baseada na tríade CID (Confidencialidade, Integridade e Disponibilidade).
- Referência a técnicas do MITRE ATT&CK quando aplicável.
- Sugestões de correção e boas práticas de segurança.
- Validação das correções implementadas.
- Análise contextualizada, solicitando informações sobre autorização e escopo antes de recomendar testes ativos.

## 📁 Estrutura do Projeto

```text
dio-agent/
├── AGENTS.md
├── README.md
├── appsec-lab/
│   ├── app_vulnerable.py
│   └── app_secure.py
├── agent/
│   ├── persona.md
│   └── knowledge/
│       └── security-basics.md
└── skills/
    └── vulnerability-analysis/
        ├── SKILL.md
        └── README.md
```

## 🧠 Especialização Desenvolvida

### Vulnerability Analysis

Foi criada uma nova skill chamada `vulnerability-analysis`, responsável por orientar o agente durante o processo de análise de vulnerabilidades.

O processo inclui:

1. Compreensão do contexto e do ambiente.
2. Confirmação de autorização e definição do escopo.
3. Identificação e análise de vulnerabilidades.
4. Avaliação de impacto e probabilidade.
5. Classificação da severidade.
6. Recomendação de medidas corretivas.
7. Validação da mitigação.

### Base de Conhecimento

Foi desenvolvido o arquivo `security-basics.md`, contendo conceitos fundamentais de segurança da informação, incluindo:

- Vulnerabilidades, ameaças e riscos.
- Tríade CID.
- SQL Injection.
- Boas práticas de desenvolvimento seguro.
- Avaliação de riscos.
- Referências ao MITRE ATT&CK.

### Persona do Agente

A persona foi adaptada para que o DIO Agent tenha uma abordagem mais voltada à segurança, priorizando análise contextualizada, responsabilidade, clareza técnica e aprendizado.

## 🧪 Laboratório Prático — SQL Injection

O projeto inclui dois exemplos em Python utilizando SQLite:

- `app_vulnerable.py`: demonstra uma autenticação vulnerável a SQL Injection por concatenação de strings.
- `app_secure.py`: apresenta a implementação corrigida utilizando consultas parametrizadas.

Os exemplos permitem comparar o comportamento das duas implementações e compreender como a parametrização ajuda a prevenir SQL Injection.

Os testes são realizados exclusivamente em ambiente local e isolado.

## ⚙️ Tecnologias e Ferramentas

- Python
- SQLite
- Markdown
- DIO Agent
- Hermes Agent
- Visual Studio Code
- MITRE ATT&CK
- Git e GitHub

## ▶️ Como Executar

1. Clone o repositório.
2. Abra a pasta do projeto no Visual Studio Code.
3. Inicie o Hermes no terminal, dentro da pasta raiz do projeto.
4. Solicite ao agente uma análise de segurança utilizando a skill `vulnerability-analysis`.

Para executar os exemplos do laboratório:

```bash
python appsec-lab/app_vulnerable.py
```

```bash
python appsec-lab/app_secure.py
```

Consulte a documentação do Hermes para instalação e configuração do ambiente.

## 📚 Aprendizados

Este projeto proporcionou a oportunidade de explorar a especialização de agentes de IA por meio de arquivos Markdown, compreender conceitos fundamentais de AppSec e praticar a identificação e correção de vulnerabilidades.

Também permitiu estudar como estruturar uma skill para orientar um agente a analisar problemas de segurança de maneira organizada, contextualizada e responsável.

## ⚠️ Aviso de Segurança

Este projeto possui finalidade exclusivamente educacional. Todos os testes devem ser realizados em ambientes próprios ou com autorização explícita. Nunca execute testes de segurança em sistemas de terceiros sem permissão.

---

**Projeto desenvolvido como parte de um desafio educacional da DIO.**

**Tema:** Inteligência Artificial aplicada à Cibersegurança | Análise de Vulnerabilidades | AppSec
