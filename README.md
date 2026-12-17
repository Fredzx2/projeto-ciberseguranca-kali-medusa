# 🔐 Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido como parte do desafio de código da **DIO**, com o objetivo de simular cenários de ataque de força bruta em um ambiente controlado e vulnerável, utilizando o **Kali Linux** e a ferramenta **Medusa**. O foco é compreender como esses ataques funcionam, documentar o processo técnico e propor medidas de mitigação.

> ⚠️ **Aviso:** Este projeto foi realizado exclusivamente em ambiente de laboratório, isolado em rede interna (*host-only*), utilizando máquinas virtuais propositalmente vulneráveis (Metasploitable 2 e DVWA). Todo o conteúdo tem fins **educacionais** e não deve ser aplicado contra sistemas reais sem autorização.

---

## 📑 Sumário

- [Objetivo](#-objetivo)
- [Ambiente utilizado](#️-ambiente-utilizado)
- [Reconhecimento inicial](#-reconhecimento-inicial)
- [Enumeração de serviços SMB](#-enumera%C3%A7%C3%A3o-de-servi%C3%A7os-smb)
- [Ataque de força bruta em FTP](#-ataque-de-for%C3%A7a-bruta-em-ftp)
- [Password Spraying em FTP](#-password-spraying-em-ftp)
- [Análise de autenticação e requisições HTTP no DVWA](#-an%C3%A1lise-de-autentica%C3%A7%C3%A3o-e-requisi%C3%A7%C3%B5es-http-no-dvwa)
- [Medidas de mitigação](#️-medidas-de-mitiga%C3%A7%C3%A3o)
- [Anotações do laboratório (.txt)](#-anota%C3%A7%C3%B5es-do-laborat%C3%B3rio-txt)
- [Estrutura do repositório](#-estrutura-do-reposit%C3%B3rio)
- [Aprendizados](#-aprendizados)

---

## 🎯 Objetivo

Configurar um ambiente de testes com duas máquinas virtuais (Kali Linux e Metasploitable 2) em rede interna, executar ataques simulados de força bruta contra o serviço **FTP**, enumerar os serviços **SMB** e analisar o formulário de login web do **DVWA**, documentando todo o processo: comandos utilizados, wordlists, resultados obtidos e recomendações de defesa.

---

## 🖥️ Ambiente utilizado

- **VirtualBox** com duas VMs em rede **host-only**:
  - **Kali Linux** — máquina atacante
  - **Metasploitable 2** — máquina alvo (vulnerável)
- IP da máquina alvo: `192.168.56.101`

Para confirmar que as duas VMs estavam rodando simultaneamente e se comunicando, foi usado no Metasploitable o comando `ip a` para descobrir o endereço IP na interface `eth0` (`192.168.56.101`), e no Kali Linux foi feito um teste de conectividade:

```
ping -c 3 192.168.56.101
```

- `ping`: testa a disponibilidade do host alvo, enviando pacotes ICMP;
- `-c 3`: limita o teste a 3 envios.

A resposta confirmou que a comunicação entre as duas máquinas estava funcionando corretamente.

[![Ambiente com Kali Linux e Metasploitable rodando e conectados](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Screenshot%20com%20tudo%20funcionando%20e%20conectado.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Screenshot%20com%20tudo%20funcionando%20e%20conectado.png)

📝 Anotações desta etapa: [Screenshot com tudo funcionando e conectado.txt](Screenshot%20com%20tudo%20funcionando%20e%20conectado.txt)

---

## 🔎 Reconhecimento inicial

O reconhecimento é a etapa inicial de um teste de segurança, usada para mapear a superfície de exposição do alvo e direcionar as análises seguintes. Foi utilizado o **Nmap**, ferramenta de reconhecimento e varredura de portas/serviços.

```
nmap -sV -oN reconhecimento.txt 192.168.56.101
```

- `-sV`: identifica a versão dos serviços em execução;
- `-oN reconhecimento.txt`: salva o resultado em um arquivo de texto ([`reconhecimento.txt`](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/Results/reconhecimento.txt));
- `192.168.56.101`: IP da máquina alvo.

Também foi feita uma varredura direcionada apenas às portas de interesse para este projeto:

```
nmap -sV -p 21,22,80,139,445 192.168.56.101
```

| Porta | Serviço |
| ----- | ------- |
| 21    | FTP     |
| 22    | SSH     |
| 80    | HTTP    |
| 139   | NetBIOS |
| 445   | SMB     |

Campos retornados pelo Nmap:

- **PORT**: número da porta e protocolo;
- **STATE**: estado da porta (aberta/fechada);
- **SERVICE**: serviço associado;
- **VERSION**: versão do software identificado.

O resultado completo (porta `open` = aceitando conexões) está disponível em [`reconhecimento.txt`](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/Results/reconhecimento.txt), revelando diversos serviços vulneráveis típicos do Metasploitable 2 (FTP, Telnet, SMB, RPC, MySQL, entre outros).

[![Resultado do Nmap nas portas 21, 22, 80, 139 e 445](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Usando%20o%20Nmap%20no%20Kali%20Linux.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Usando%20o%20Nmap%20no%20Kali%20Linux.png)

📝 Anotações desta etapa: [Usando NMap.txt](Usando%20NMap.txt)

---

## 📂 Enumeração de serviços SMB

### Portas abertas

**SMB (Server Message Block)** é um protocolo usado para compartilhamento de recursos em rede, como arquivos, pastas e impressoras. Suas portas mais comuns são:

| Porta   | Uso                       |
| ------- | ------------------------- |
| 139/TCP | SMB sobre NetBIOS         |
| 445/TCP | SMB diretamente sobre TCP |

A varredura confirmou as duas portas abertas, rodando **Samba smbd 3.X - 4.X**.

[![Portas 139 e 445 abertas no SMB](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Portas%20abertas%20no%20SMB.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Portas%20abertas%20no%20SMB.png)

📝 Anotações: [Portas abertas em SMB.txt](Portas%20abertas%20em%20SMB.txt)

### Compartilhamentos visíveis

Para verificar quais compartilhamentos estão acessíveis sem autenticação:

```
smbclient -L //192.168.56.101 -N
```

- `smbclient`: cliente para acessar serviços SMB;
- `-L`: lista os compartilhamentos disponíveis;
- `//IP`: define o servidor SMB alvo;
- `-N`: tenta a conexão sem solicitar senha (null session).

[![Compartilhamentos SMB listados via smbclient](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Enumerar%20compartilhamentos%20SMB.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Enumerar%20compartilhamentos%20SMB.png)

**Resultado:** o login anônimo (null session) foi aceito e o servidor listou 5 compartilhamentos: `print$` (drivers de impressora), `tmp`, `opt`, `IPC$` e `ADMIN$`. A resposta também mostrou o workgroup `WORKGROUP`, o nome da máquina (`METASPLOITABLE`) e a versão do Samba (3.0.20-Debian). Ou seja, qualquer pessoa na rede consegue ver o que está compartilhado sem informar senha.

📝 Anotações: [Enumeração compartilhamentos SMB.txt](Enumera%C3%A7%C3%A3o%20compartilhamentos%20SMB.txt)

### Enumeração de usuários

```
enum4linux -U 192.168.56.101
```

- `-U`: solicita informações sobre usuários do servidor SMB.

Esse tipo de enumeração pode revelar nomes de contas, informações de usuários, possíveis configurações de exposição e se o servidor permite consultas sem autenticação — um indício claro de má configuração de segurança.

[![Enumeração de usuários via enum4linux - parte 1](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Enum%20de%20usuarios1.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Enum%20de%20usuarios1.png) [![Enumeração de usuários via enum4linux - parte 2](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Enum%20de%20usuarios2.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Enum%20de%20usuarios2.png) [![Enumeração de usuários via enum4linux - parte 3](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Enum%20de%20usuarios3.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Enum%20de%20usuarios3.png) [![Enumeração de usuários via enum4linux - parte 4](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Enum%20de%20usuarios4.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Enum%20de%20usuarios4.png) [![Enumeração de usuários via enum4linux - parte 5](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Enum%20de%20usuarios5.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Enum%20de%20usuarios5.png)

**Resultado:** o servidor aceitou sessão anônima (usuário e senha vazios) e o `enum4linux` listou **35 contas** sem precisar de autenticação. Entre elas estão contas de usuário como `msfadmin`, `user` e `service`, a conta `root` e várias contas de serviços (`ftp`, `sshd`, `telnetd`, `mysql`, `postgres`, `tomcat55`, entre outras). Os nomes `msfadmin` e `user` são os mesmos usados nas wordlists dos testes de FTP, o que mostra como essa enumeração ajuda a montar listas de usuários para ataques de autenticação.

📝 Anotações: [Enumeração de usuários.txt](Enumera%C3%A7%C3%A3o%20de%20usu%C3%A1rios.txt)

---

## 🔑 Ataque de força bruta em FTP

Foi realizado um ataque de força bruta contra o serviço **FTP (porta 21)** usando o **Medusa**, ferramenta de auditoria de autenticação do Kali Linux, com o objetivo de testar a resistência do serviço a tentativas de login e identificar uma credencial válida.

Foram usadas duas wordlists simples, criadas diretamente no terminal:

```
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

[![Criação da wordlist de usuários (users.txt)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Cria%C3%A7%C3%A3o%20de%20usuarios%20pra%20teste.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Cria%C3%A7%C3%A3o%20de%20usuarios%20pra%20teste.png) [![Criação da wordlist de senhas (pass.txt)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Cria%C3%A7%C3%A3o%20de%20senhas%20pra%20teste.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Cria%C3%A7%C3%A3o%20de%20senhas%20pra%20teste.png)

- [`users.txt`](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/Wordlists/users.txt) — usuários a serem testados;
- [`pass.txt`](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/Wordlists/pass.txt) — senhas a serem testadas.

```
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 1 -f -O ftp-medusa.txt
```

| Parâmetro | Significado                                                 |
| --------- | ----------------------------------------------------------- |
| `-h`      | IP do host alvo                                             |
| `-U`      | Arquivo com a lista de usuários                             |
| `-P`      | Arquivo com a lista de senhas                               |
| `-M ftp`  | Módulo/serviço a ser atacado                                |
| `-t 1`    | Número de tentativas concorrentes por vez                   |
| `-f`      | Interrompe o teste assim que encontra uma credencial válida |
| `-O`      | Salva o resultado no arquivo informado                      |

**Resultado** ([`ftp-medusa.txt`](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/Results/ftp-medusa.txt)):

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

O Medusa testou as combinações da wordlist até encontrar a credencial válida `msfadmin:msfadmin`.

[![Ataque de força bruta em FTP com Medusa](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Ataque_de_for%C3%A7a_bruta_em_FTP.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Ataque_de_for%C3%A7a_bruta_em_FTP.png)

📝 Anotações: [Ataque de força bruta em FTP.txt](Ataque%20de%20for%C3%A7a%20bruta%20em%20FTP.txt)

---

## 🎯 Password Spraying em FTP

Diferente da força bruta tradicional, o **Password Spraying** testa **uma única senha** contra **vários usuários**, em vez de testar várias senhas contra um único usuário. Essa técnica é usada para evitar bloqueios de conta por excesso de tentativas e é mais difícil de detectar.

| Técnica           | Lógica                      |
| ----------------- | --------------------------- |
| Força bruta       | Muitas senhas × um usuário  |
| Password Spraying | Uma senha × vários usuários |

```
medusa -h 192.168.56.101 -U users.txt -p msfadmin -M ftp -t 1 -f -O ftp-spraying.txt
```

| Parâmetro      | Significado                                   |
| -------------- | --------------------------------------------- |
| `-U users.txt` | Usa vários nomes de usuário                   |
| `-p msfadmin`  | Usa uma única senha para todos os usuários    |
| `-M ftp`       | Testa o serviço FTP                           |
| `-t 1`         | Uma tentativa por vez                         |
| `-f`           | Interrompe ao encontrar uma combinação válida |
| `-O`           | Salva o resultado                             |

Usuários da wordlist ([`users.txt`](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/Wordlists/users.txt)): `user`, `msfadmin`, `admin` e `root`, cada um combinado com a senha `msfadmin`. O teste foi interrompido (`-f`) assim que encontrou uma combinação válida, o que aconteceu com o usuário `msfadmin`.

**Resultado** ([`ftp-spraying.txt`](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/Results/ftp-spraying.txt)):

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

[![Password Spraying com Medusa em FTP](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Password%20Spraying.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Password%20Spraying.png)

📝 Anotações: [Password Spraying em FTP.txt](Password%20Spraying%20em%20FTP.txt)

---

## 🌐 Análise de autenticação e requisições HTTP no DVWA

O alvo desta etapa foi o formulário de login do **DVWA (Damn Vulnerable Web Application)**, acessado em:

```
http://192.168.56.101/dvwa/
```

Foi feita uma tentativa de login mal-sucedida com o usuário `fred` e senha `fred123`, e o formulário de autenticação foi analisado por meio das requisições HTTP trocadas entre navegador e servidor, observando parâmetros enviados, cookies de sessão e respostas do servidor.

A mensagem **"Login failed"** confirmou que a tentativa de autenticação não foi aceita.

### Análise das requisições HTTP

| Código | Método | Recurso          | Significado                                                                                                                                                        |
| ------ | ------ | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 302    | POST   | `login.php`      | O navegador enviou os dados do formulário (usuário/senha) e o servidor respondeu com um redirecionamento — comportamento típico após uma tentativa de login falha. |
| 200    | GET    | `login.php`      | A página de login foi recarregada com sucesso.                                                                                                                     |
| 200    | GET    | `login.css`      | Arquivo CSS responsável pela aparência da página carregado corretamente.                                                                                           |
| 200    | GET    | `login_logo.png` | Logo do DVWA carregado (em cache, sem nova requisição ao servidor).                                                                                                |
| 404    | GET    | `favicon.ico`    | O navegador buscou o ícone da aba, mas o servidor não o encontrou.                                                                                                 |

> `http://` indica que a conexão não utiliza criptografia (sem HTTPS), o que expõe os dados do formulário, incluindo credenciais, em texto claro na rede.

[![Tela de login do DVWA após tentativa sem sucesso](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Site%20DVWA%20aberto.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Site%20DVWA%20aberto.png) [![Requisições HTTP da tentativa de login no DVWA, analisadas na aba Rede do navegador](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/raw/main/images/Site%20DVWA%20com%20tentativa%20de%20login.png)](https://github.com/Fredzx2/projeto-ciberseguranca-kali-medusa/blob/main/images/Site%20DVWA%20com%20tentativa%20de%20login.png)

📝 Anotações: [Analise de login no DVWA.txt](Analise%20de%20login%20no%20DVWA.txt)

---

## 🛡️ Medidas de mitigação

A partir dos testes realizados, as principais recomendações de defesa identificadas foram:

- **Senhas fortes e não comuns**: uso de senhas longas, com caracteres variados, evitando padrões previsíveis (como `123456`, `password`, `qwerty`) e credenciais padrão (como `msfadmin:msfadmin`);
- **Limitação de tentativas de autenticação** (bloqueio temporário ou permanente após X tentativas falhas) e *rate limiting*;
- **Ferramentas de bloqueio automático**, como o *fail2ban*, para banir IPs com muitas falhas de login;
- **Autenticação multifator (MFA)**;
- **Monitoramento de tentativas malsucedidas** (logs e alertas), inclusive para detectar password spraying;
- **CAPTCHA** em formulários de login, quando apropriado;
- Uso de **HTTPS** para evitar exposição de credenciais em texto claro;
- Desabilitar **null sessions** e restringir enumeração anônima em serviços SMB;
- Manter serviços e versões de software atualizados, evitando versões antigas e conhecidamente vulneráveis (como as encontradas no Metasploitable 2).

📝 Anotações: [Mitigação.txt](Mitiga%C3%A7%C3%A3o.txt)

---

## 📝 Anotações do laboratório (.txt)

Além dos resultados em `Results/`, o repositório contém as anotações de cada etapa, na raiz do projeto:

| Etapa                 | Arquivo |
| --------------------- | ------- |
| Ambiente funcionando  | [Screenshot com tudo funcionando e conectado](Screenshot%20com%20tudo%20funcionando%20e%20conectado.txt) |
| Reconhecimento (Nmap) | [Usando NMap](Usando%20NMap.txt) |
| Portas SMB            | [Portas abertas em SMB](Portas%20abertas%20em%20SMB.txt) |
| Compartilhamentos SMB | [Enumeração compartilhamentos SMB](Enumera%C3%A7%C3%A3o%20compartilhamentos%20SMB.txt) |
| Usuários              | [Enumeração de usuários](Enumera%C3%A7%C3%A3o%20de%20usu%C3%A1rios.txt) |
| Força bruta FTP       | [Ataque de força bruta em FTP](Ataque%20de%20for%C3%A7a%20bruta%20em%20FTP.txt) |
| Password Spraying     | [Password Spraying em FTP](Password%20Spraying%20em%20FTP.txt) |
| Formulário web (DVWA) | [Análise de login no DVWA](Analise%20de%20login%20no%20DVWA.txt) |
| Defesa                | [Mitigação](Mitiga%C3%A7%C3%A3o.txt) |

---

## 📁 Estrutura do repositório

```
.
├── README.md
├── Ataque de força bruta em FTP.txt
├── Analise de login no DVWA.txt
├── Enumeração compartilhamentos SMB.txt
├── Enumeração de usuários.txt
├── Mitigação.txt
├── Password Spraying em FTP.txt
├── Portas abertas em SMB.txt
├── Screenshot com tudo funcionando e conectado.txt
├── Usando NMap.txt
├── Results/
│   ├── reconhecimento.txt
│   ├── ftp-medusa.txt
│   └── ftp-spraying.txt
├── Wordlists/
│   ├── users.txt
│   └── pass.txt
└── images/
    ├── Screenshot com tudo funcionando e conectado.png
    ├── Usando o Nmap no Kali Linux.png
    ├── Portas abertas no SMB.png
    ├── Enumerar compartilhamentos SMB.png
    ├── Enum de usuarios1.png
    ├── Enum de usuarios2.png
    ├── Enum de usuarios3.png
    ├── Enum de usuarios4.png
    ├── Enum de usuarios5.png
    ├── Criação de usuarios pra teste.png
    ├── Criação de senhas pra teste.png
    ├── Ataque_de_força_bruta_em_FTP.png
    ├── Password Spraying.png
    ├── Site DVWA aberto.png
    └── Site DVWA com tentativa de login.png
```

---

## 📚 Aprendizados

Com este projeto foi possível:

- Compreender a diferença prática entre **força bruta** e **password spraying**;
- Utilizar o **Kali Linux** e a ferramenta **Medusa** para testes de autenticação em serviços FTP;
- Realizar **reconhecimento e enumeração** de serviços com Nmap, smbclient e enum4linux;
- Analisar o comportamento de um formulário de login web por meio das requisições HTTP;
- Documentar tecnicamente um teste de segurança de ponta a ponta, do reconhecimento à mitigação;
- Reforçar a importância de boas práticas de segurança (senhas fortes, MFA, limitação de tentativas, monitoramento) para reduzir a superfície de ataque.

---

*Projeto desenvolvido para fins educacionais, como parte do desafio de código da [DIO](https://www.dio.me/).*
