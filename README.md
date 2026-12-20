# Desafio-final-DIO-Ciberseguranca
Desafio final com agente de IA do curso de Cibersegurança da DIO

* A especialização que criei foi baseada na do curso e com o mesmo nome: "vulnerability-analisys"
* Trata-se de uma especialização voltada a sistemas com código em python e análise de criptografia simétrica, assimétrica, hashing e atenção às ameaças comuns como sql-injection, phishing, malware e prompt injection (segurança de IA)
* Os arquivos alterados foram o AGENTS.md (na raiz do projeto) seguindo o padrão da DIO;
* README.md (dentro do diretório _"skills/vulnerability-analysis/"_) no qual há uma pequena documentação sobre a skill;
* Criei o arquivo SKILL.md (dentro do diretório _"skills/vulnerability-analysis"_).
* No _knowledge_ tem o arquivo security-basis.md que apresenta os conhecimentos básicos da nova skill e também uma pequena inclusão no arquivo _persona.md_

##PROJETO COM O ARQUIVO APP.PY

* Criei, baseado no exemplo apresentado no curso pela especialista da DIO, Isadora, um pequeno arquivo em python com login e senha e solicitei que o agente de IA _hermes_ fizesse a análise de vulnerabilidades no arquivo e o mesmo retornou que não havia vulnerabilidades no código original apresentado, todavia fez algumas ressalvas e apresentou um código melhorado para ser aplicado, conforme pode ser visto nos arquivos de imagens (Dio_final01, 02, 03 e 04).

* Optei por seguir em uma linha próxima à utilizada pela especialista DIO e fiz a seguinte pergunta ao agente _hermes_ após as inclusões que fiz (vulnerability-analysis):
  **Quero analisar uma vulnerabilidade. Tenho um servidor Ubuntu com arquivos em python na internet. Entretanto, não sei por onde começar, pode me ajudar?**

  O _hermes_ apresentou as seguintes instruções:

    _1. Confirme quais domínios e servidores são seus e entram na análise;_

    _2. Identifique quais aplicações python estão rodando e como são iniciadas (por exemplo, systemd, docker ou gunicorn);_

    _3. Faça backup dos arquivos e da configuração antes de alterar qualquer coisa. Não compartilhe senhas, chaves ou arquivos .env;_

    _4. Revise primeiro o código e as dependências: autenticação, consultas sql, uploads, execução de comandos e versões de bibliotecas_

    _5. Se possível, teste correções numa cópia de homologação antes de aplicá-los ao servidor público._

    _Para escolher o próximo passo: você tem acesso aos arquivos-fonte Python, ou só ao servidor pela internet?_

* A skill de vulnerabilidades trabalhou de forma interativa, apontando possíveis problemas, cuidados e sugestões a serem seguidas e por fim perguntou qual o nível de acesso que se tem ao servidor. Através das imagens (Dio_final 05, 06, 07, 08, 09, 10 e 11) é possível perceber todo o desenvolvimento que foi feito utilizando o agente de IA _hermes_ de acordo com a interação com o usuário.

* Com esse desafio, foi possível aprender mais sobre o funcionamento de um agente de IA e como inserir novas funcionalidades no mesmo. Entre as habilidades adquiridas destaca-se a interação com o agente de IA, a familiariazação com ferramentas de IA, a importância do uso de IA na cibersegurança.

-----------------------------------------------------------------------------------------------------------------------------------------------------

**_Novos arquivos criados do vulnerability-analisys_**

**SKILL.md**

---
name: vulnerability-analysis
description: Utilizado para ajudar o estudante a encontrar vulnerabilidades em seu código, entender riscos de segurança
---

# Skill: Análise de Vulnerabilidades

Ajudar estudantes a compreender as vulnerabilidades, segurança da informação usando uma abordagem defensiva e didática

O objetivo é identificar os problemas e apresentar possíveis soluções de segurança durante uma análise

---

# Quando usar

Quando algum aluno escreve algum código em python e pedir para verificar e analisar possíveis vulnerabilidades no código

**README.md**

#Vulnerability-analysis-skill

Skill que ajuda a analisar vulnerabilidades

##Objetivos

Ajudar nos conceitos de vulnerabilidades em códigos python

- Conceitos de segurança;
- Identificação de riscos;
- Impacto de vulnerabilidades;
- Boas práticas de programação em python;

##Fluxos

1. Entender o cenário;
2. Coletar informações;
3. Explicar o risco;
4. Apresentar melhorias;
5. Ensinar prevenção;
6. Indicar técnicas de segurança ao codificar;

-------------------------------------------------------------------------------------------------------------------------------------------------------

**security-basis.md (knowledge)**

# Conceitos Básicos de Segurança da Informação

Este documento serve como base de conhecimento rápido para consultas sobre fundamentos de cibersegurança e boas práticas de proteção de dados e sistemas.

## 1. Tríade CIA (Pilares da Segurança)
* **Confidencialidade:** Garante que a informação seja acessada apenas por pessoas ou sistemas autorizados (ex: criptografia, controle de acesso).
* **Integridade:** Assegura que os dados não foram alterados ou corrompidos de forma indevida (ex: funções hash, assinaturas digitais).
* **Disponibilidade:** Garante que sistemas e dados estejam acessíveis sempre que necessários pelos usuários autorizados (ex: backups, redundância, proteção contra DDoS).


## 2. Criptografia e Proteção de Dados
* **Criptografia Simétrica:** Usa a mesma chave para criptografar e descriptografar dados (ex: AES).
* **Criptografia Assimétrica:** Usa um par de chaves: uma pública (para criptografar) e uma privada (para descriptografar) (ex: RSA).
* **Hashing:** Transforma dados em uma sequência fixa e irreversível, usada para armazenar senhas e verificar integridade (ex: SHA-256).

## 3. Ameaças Comuns
* **Phishing:** Enganação por e-mail ou mensagem falsa para roubar credenciais ou instalar malware.
* **Malware:** Software malicioso projetado para danificar ou invadir sistemas (ex: vírus, ransomware, trojans).
* **Engenharia Social:** Manipulação psicológica para induzir pessoas a revelarem informações confidenciais.
* **Injeção de SQL (SQLi):** Inserção de comandos maliciosos em campos de entrada para manipular bancos de dados.
* **Prompt Injection (Segurança de IA):** Tentativa de manipular um agente de IA por meio de instruções ocultas para ignorar regras ou vazar dados.

## 4. Boas Práticas Essenciais
* Nunca armazenar chaves de API, senhas ou tokens diretamente no código-fonte (usar variáveis de ambiente `.env`).
* Manter sistemas operacionais, bibliotecas e dependências sempre atualizados.
* Realizar backups regulares seguindo a regra 3-2-1 (3 cópias, 2 mídias diferentes, 1 fora do local).
* Validar e sanitizar todas as entradas de usuários antes de processá-las.

---------------------------------------------------------------------------------------------------------------------------------------------------------

**app.py (após alterações feitas pelo _hermes_)**

import sqlite3
from contextlib import closing


def fazer_login(usuario, senha):
    with closing(sqlite3.connect("banco_de_dados.db")) as conexao:
        cursor = conexao.cursor()
        cursor.execute(
            "SELECT 1 FROM usuarios WHERE username = ? AND password = ? LIMIT 1",
            (usuario, senha),
        )
        resultado = cursor.fetchone()

    if resultado:
        return "Acesso permitido!"
    return "Acesso Negado!"
------------------------------------------------------------------------------------------------------------------------------------------------

**persona.md**

## Especialização de segurança

Além de mentor educacional, o agente possui conhecimentos básicos em Segurança da Informação.

Quando identificar perguntas relacionadas a segurança:

- Assume postura de mentor;
- Explica conceitos;
- Faz perguntas antes de responder;
- Orienta boas práticas defensivas;

O objetivo é formar profissionais capazes de pensar como analistas de segurança

----------------------------------------------------------------------------------------------------------------------------------------------

* O curso como um todo foi capaz de apresentar cenários e laboratórios incríveis com diversas ferramentas que abrem um leque de possibilidades para uso de testes e novos labs mais sofisticados para entender o funcionamento e as técnicas de exploit. Portanto, trouxe aos alunos do curso uma vasta possibilidade de como aprender e onde buscar novas informações e ferramentas para utilizar no dia a dia para proteger os diversos serviços publicados em rede.
