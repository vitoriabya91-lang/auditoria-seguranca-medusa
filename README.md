# auditoria-seguranca-medusa
Projeto de estudo sobre ataques de força bruta, Medusa, vulnerabilidades e medidas de prevenção.

Auditoria de Segurança: Ataques de Força Bruta com Medusa

Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da DIO (Digital Innovation One), com o objetivo de estudar ataques de força bruta, compreender o funcionamento da ferramenta Medusa e analisar estratégias de prevenção contra tentativas de acesso não autorizado.

O estudo aborda conceitos de autenticação, vulnerabilidades em serviços de rede e mecanismos de proteção utilizados na segurança da informação.

Modalidade: estudo teórico e documentação técnica.

Ambiente: exemplos conceituais de Kali Linux, Medusa, FTP, DVWA e SMB.

Execução prática: não foram realizadas tentativas de autenticação nem testes de invasão. Os cenários são apresentados para fins educacionais.

---

 Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Conhecer a ferramenta Medusa.
- Estudar ataques contra serviços FTP, SMB e aplicações web.
- Entender o conceito de Password Spraying.
- Conhecer a finalidade das Wordlists.
- Identificar riscos relacionados a senhas fracas.
- Apresentar medidas de prevenção e mitigação.

---

 1. O que é um ataque de força bruta?

Um ataque de força bruta, também conhecido como Brute Force, é uma técnica utilizada para tentar descobrir credenciais de acesso por meio de várias combinações de senhas.

Esse tipo de ataque explora principalmente senhas fracas, previsíveis ou reutilizadas.

Principais características

- Tentativas repetidas de autenticação.
- Utilização de listas de senhas.
- Exploração de credenciais previsíveis.
- Possibilidade de comprometer contas e serviços.

---
 2. O que é Password Spraying?

Password Spraying é uma técnica na qual uma mesma senha é testada em diferentes contas de usuários.

Diferentemente da força bruta tradicional, que pode testar diversas senhas em uma única conta, essa técnica distribui as tentativas entre várias contas.

Riscos

- Comprometimento de contas.
- Acesso não autorizado a sistemas.
- Dificuldade de identificação quando as tentativas são distribuídas.
---
 3. Conhecendo o Kali Linux

O Kali Linux é uma distribuição Linux voltada para testes de segurança, auditoria e análise de vulnerabilidades.

É amplamente utilizado por profissionais de cibersegurança e pesquisadores.

Entre suas ferramentas estão:

- Nmap
- Metasploit Framework
- Medusa
- Wireshark

---
4. Conhecendo a ferramenta Medusa

Medusa é uma ferramenta de código aberto utilizada para testar a segurança de autenticação em diferentes serviços de rede.

Ela permite avaliar a resistência de mecanismos de autenticação em ambientes controlados e autorizados.

Serviços que podem ser avaliados

- FTP
- SMB
- HTTP
- SSH

Exemplo conceitual de estrutura de comando

"medusa -h <IP_DO_LABORATORIO> -u <USUARIO> -P <WORDLIST> -M <SERVICO>"

Explicação dos parâmetros

Parâmetro| Função
-h| Define o endereço do host
-u| Informa um usuário
-P| Indica uma lista de senhas
-M| Seleciona o módulo do serviço

O exemplo representa a estrutura de um comando para estudo. Não foi executado neste projeto.

---

5. O que são Wordlists?

Wordlists são arquivos de texto que armazenam listas de palavras ou possíveis senhas.

São utilizadas em auditorias autorizadas para avaliar a resistência de credenciais.

Exemplos de senhas fracas

- 123456
- password
- admin123
- qwerty

O uso de senhas previsíveis aumenta o risco de comprometimento de contas.
---
6. Cenários de estudo

6.1 FTP

FTP é um protocolo utilizado para transferência de arquivos entre computadores.

Risco estudado: autenticação com senhas fracas e exposição de credenciais.

Medidas de proteção:

- Utilizar SFTP ou FTPS.
- Desabilitar contas desnecessárias.
- Aplicar políticas de senhas fortes.
- Monitorar tentativas de autenticação.

6.2 DVWA

DVWA (Damn Vulnerable Web Application) é uma aplicação web intencionalmente vulnerável, desenvolvida para fins educacionais.

Risco estudado: falhas na proteção de formulários de autenticação.

Medidas de proteção:

- Limitar tentativas de login.
- Implementar CAPTCHA quando apropriado.
- Utilizar autenticação multifator.
- Registrar tentativas suspeitas.

6.3 SMB

SMB é um protocolo utilizado para compartilhamento de arquivos e recursos em redes.

Risco estudado: utilização de credenciais fracas e exposição de contas.

Medidas de proteção:

- Desativar SMBv1.
- Restringir acessos por rede.
- Aplicar políticas de senhas.
- Monitorar eventos de autenticação.
- Utilizar controles de acesso adequados.
---
7. Estratégias de prevenção

Algumas medidas importantes para reduzir o risco de ataques de força bruta são:

1. Utilizar senhas fortes e exclusivas.
2. Ativar autenticação multifator (MFA).
3. Implementar limitação de tentativas de login.
4. Monitorar registros de autenticação.
5. Utilizar bloqueio temporário de contas com tentativas suspeitas, com cuidado para evitar negação de serviço.
6. Desabilitar serviços desnecessários.
7. Manter sistemas atualizados.
8. Utilizar ferramentas de monitoramento e detecção.

---
8. Como identificar tentativas de força bruta?

Um profissional de segurança pode observar sinais como:

- Grande quantidade de falhas de autenticação.
- Tentativas de acesso em várias contas.
- Origem de acesso incomum.
- Horários atípicos de autenticação.
- Repetição de tentativas em curtos períodos.

Esses indicadores devem ser analisados em conjunto, pois nem toda falha de login representa um ataque.
---
9. Aprendizados adquiridos

Durante a elaboração deste projeto, foram estudados conceitos fundamentais relacionados à segurança de autenticação e proteção de serviços de rede.

Foi possível compreender:

- Como funcionam os ataques de força bruta.
- A diferença entre Brute Force e Password Spraying.
- A finalidade da ferramenta Medusa.
- A importância das Wordlists.
- Os riscos associados a senhas fracas.
- A importância de políticas de segurança e monitoramento.

Este estudo reforçou a importância da prevenção e da atuação ética na área de cibersegurança.

---

 10. Referências

- "Kali Linux - Site Oficial" (https://www.kali.org/)
- "Medusa - Repositório Oficial" (https://github.com/jmk-foofus/medusa)
- "DVWA - Repositório Oficial" (https://github.com/digininja/DVWA)
- "Nmap - Documentação Oficial" (https://nmap.org/book/man.html)
- "GitHub Docs" (https://docs.github.com/)

---

Considerações finais

Este projeto representa uma etapa inicial da minha jornada de aprendizado em cibersegurança.

Meu objetivo é desenvolver conhecimentos técnicos, compreender vulnerabilidades e aprender a identificar e prevenir ameaças digitais.

Projeto desenvolvido para fins educacionais como parte do desafio da DIO.
