# Desafio-final-DIO-GuardAI---Ciberseguran-a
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

* O curso como um todo foi capaz de apresentar cenários e laboratórios incríveis com diversas ferramentas que abrem um leque de possibilidades para uso de testes e novos labs mais sofisticados para entender o funcionamento e as técnicas de exploit. Portanto, trouxe aos alunos do curso uma vasta possibilidade de como aprender e onde buscar novas informações e ferramentas para utilizar no dia a dia para proteger os diversos serviços publicados em rede.
