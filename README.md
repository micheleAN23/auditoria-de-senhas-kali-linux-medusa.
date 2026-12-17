Auditoria de Senhas com Kali Linux e Medusa

  Sobre o Projeto

Este projeto foi desenvolvido como parte de um desafio prático da plataforma DIO, com o objetivo de estudar técnicas de auditoria de segurança, especialmente ataques de força bruta (*Brute Force*) e Password Spraying.

A proposta é compreender como ferramentas utilizadas em testes de segurança podem identificar fragilidades em mecanismos de autenticação, além de conhecer medidas preventivas para proteger sistemas e serviços contra acessos não autorizados.

Os estudos são direcionados a ambientes controlados e exclusivamente educacionais.

  Objetivos

- Compreender o funcionamento dos ataques de força bruta.
- Conhecer a ferramenta Medusa e suas funcionalidades.
- Explorar os recursos do Kali Linux.
- Entender vulnerabilidades em serviços FTP, SMB e aplicações Web.
- Identificar riscos relacionados ao uso de senhas fracas.
- Conhecer medidas de prevenção contra ataques de autenticação.
- Desenvolver documentação técnica utilizando GitHub.

  Ferramentas e Tecnologias

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Distribuição Linux voltada para testes de segurança. |
| Medusa | Ferramenta utilizada para auditoria de autenticação. |
| VirtualBox | Virtualização de sistemas operacionais. |
| Metasploitable 2 | Máquina virtual intencionalmente vulnerável para estudos. |
| DVWA | Aplicação Web vulnerável para treinamento de segurança. |
| Nmap | Ferramenta de descoberta de hosts e análise de serviços. |
| GitHub | Hospedagem e documentação do projeto. |

  1. Entendendo os Ataques de Força Bruta

Um ataque de força bruta consiste em realizar diversas tentativas de autenticação utilizando diferentes combinações de usuários e senhas até encontrar uma combinação válida.

Esse tipo de ataque pode explorar senhas fracas, previsíveis ou reutilizadas.

 Principais tipos de ataques

Brute Force:

Consiste em testar diversas combinações de senhas para tentar descobrir a credencial correta de uma conta.

Password Spraying:

Consiste em testar uma mesma senha ou um pequeno conjunto de senhas em várias contas diferentes, buscando evitar bloqueios por excesso de tentativas em uma única conta.

Credential Stuffing:

Utiliza combinações de usuários e senhas previamente expostas em vazamentos de dados para tentar acessar outros serviços.

  2. Conhecendo o Kali Linux

O Kali Linux é uma distribuição baseada em Debian, desenvolvida para atividades de segurança da informação, auditoria e testes de penetração.

Entre suas ferramentas estão:

- Medusa;
- Nmap;
- Wireshark;
- Metasploit Framework;
- Hydra.

O Kali Linux permite que profissionais estudem vulnerabilidades e avaliem a segurança de sistemas em ambientes autorizados.

  3. Conhecendo o Medusa

O Medusa é uma ferramenta de código aberto utilizada para realizar testes de autenticação em diferentes serviços.

Ela permite avaliar a resistência de mecanismos de autenticação em ambientes controlados.

Entre os protocolos suportados estão:

- FTP;
- SMB;
- HTTP;
- SSH;
- Telnet.

Seu uso deve ocorrer somente em sistemas próprios ou com autorização expressa.

  4. Serviços analisados

 FTP

O FTP (File Transfer Protocol) é um protocolo utilizado para transferência de arquivos entre computadores.

Uma configuração insegura, especialmente quando utiliza autenticação sem criptografia, pode expor credenciais durante a comunicação.

Possíveis riscos:
- Senhas fracas;
- Credenciais transmitidas sem proteção;
- Acessos não autorizados;
- Configurações inadequadas de permissões.

 Aplicações Web (DVWA)

O DVWA é uma aplicação Web intencionalmente vulnerável, desenvolvida para fins educacionais.

Ela permite estudar diferentes vulnerabilidades, incluindo falhas relacionadas à autenticação.

Possíveis riscos:
- Ausência de limitação de tentativas;
- Senhas previsíveis;
- Falta de mecanismos de proteção;
- Sessões mal configuradas.

 SMB

O SMB (Server Message Block) é um protocolo utilizado para compartilhamento de arquivos e recursos em redes.

Quando configurado incorretamente, pode permitir tentativas indevidas de autenticação e exposição de informações.

Possíveis riscos:
- Senhas fracas;
- Contas desnecessárias;
- Permissões excessivas;
- Compartilhamentos desprotegidos.

  5. Ambiente de Laboratório

Para a realização dos estudos, a proposta é utilizar duas máquinas virtuais:

Máquina 1: Kali Linux**
- Sistema utilizado para executar ferramentas de auditoria.
- Contém o Medusa e o Nmap.

Máquina 2: Metasploitable 2**
- Sistema intencionalmente vulnerável.
- Utilizado como ambiente de testes.

Ambiente complementar: DVWA**
- Aplicação Web vulnerável para estudos de autenticação.

A comunicação entre as máquinas deve ocorrer em uma rede virtual isolada, evitando qualquer exposição de serviços vulneráveis à rede externa.

 6. Comandos e exemplos de utilização

Verificando a versão do Medusa

```bash
medusa -h
```

 Consultando os recursos do Nmap

```bash
nmap --help
```

 Verificando interfaces de rede

```bash
ip addr
```

 Consultando serviços disponíveis em um laboratório autorizado

```bash
nmap -sV 192.168.56.101
```

O endereço acima é apenas um exemplo de IP para uma máquina virtual em uma rede de laboratório.

 Exemplo de wordlist

Uma wordlist é um arquivo de texto que contém palavras ou senhas utilizadas em avaliações de segurança.

Exemplo de conteúdo:

```text
admin123
senha123
12345678
teste123
password
```

Essas palavras são apenas exemplos educacionais e não devem ser utilizadas como senhas reais.

  7. Medidas de Prevenção

Existem diversas medidas que ajudam a proteger sistemas contra ataques de força bruta.

1. Utilizar senhas fortes**

Criar senhas longas, únicas e difíceis de adivinhar.

2. Autenticação multifator (MFA)

Adicionar uma segunda etapa de verificação para dificultar acessos indevidos.

3. Limitação de tentativas

Implementar limites de tentativas de autenticação e mecanismos de espera progressiva.

4. Monitoramento de acessos

Registrar tentativas de login e identificar comportamentos suspeitos.

5. Bloqueio de contas

Aplicar políticas de bloqueio temporário quando houver tentativas excessivas de autenticação.

6. Criptografia

Utilizar protocolos seguros para proteger informações transmitidas pela rede.

7. Atualizações

Manter sistemas operacionais, aplicações e serviços atualizados.

  8. Análise e Aprendizados

O estudo dos ataques de força bruta demonstra como mecanismos de autenticação podem se tornar pontos vulneráveis quando não existem políticas adequadas de segurança.

Também foi possível compreender a importância de ferramentas como Kali Linux, Medusa e Nmap no contexto da auditoria de segurança.

Outro ponto importante é que a proteção de sistemas não depende exclusivamente de senhas complexas. É necessário combinar diferentes mecanismos de segurança, monitoramento e controle de acesso.

  9. Conclusão

A realização deste projeto contribui para ampliar os conhecimentos sobre segurança da informação e identificação de vulnerabilidades relacionadas à autenticação.

O estudo dos ataques de força bruta, Password Spraying e das ferramentas de auditoria demonstra a importância de compreender como ameaças digitais funcionam para desenvolver estratégias de proteção mais eficientes.

Além disso, a documentação do projeto permite organizar os conhecimentos adquiridos e compartilhar o aprendizado com outras pessoas interessadas na área de Cibersegurança.

  Aviso de Segurança

Este projeto possui finalidade exclusivamente educacional.

Qualquer atividade de auditoria deve ser realizada somente em ambientes próprios, laboratórios isolados ou sistemas com autorização expressa.

  Autora

Estudante de Análise e Desenvolvimento de Sistemas (ADS).

Projeto desenvolvido como atividade prática de estudos em Cibersegurança pela plataforma DIO.
