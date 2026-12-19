# Auditoria de Segurança com Kali Linux e Medusa

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da [DIO], com o objetivo de estudar e simular ataques de força bruta e password spraying em um ambiente controlado.

Utilizando o Kali Linux, a ferramenta Medusa e máquinas virtuais vulneráveis, foram exploradas técnicas de enumeração de serviços, identificação de usuários e avaliação da segurança de mecanismos de autenticação.

O foco do projeto é compreender como essas vulnerabilidades podem ser exploradas e, principalmente, quais medidas podem ser aplicadas para preveni-las.

## Objetivos

- Identificar serviços e portas abertas em uma máquina-alvo.
- Realizar enumeração de serviços utilizando Nmap.
- Compreender e simular ataques de força bruta em FTP.
- Testar mecanismos de autenticação em aplicações web utilizando DVWA.
- Estudar password spraying e enumeração SMB.
- Identificar riscos relacionados ao uso de senhas fracas.

## Ambiente de laboratório

Os testes foram planejados para um ambiente isolado, utilizando máquinas virtuais.

| Componente | Descrição |
|---|---|
| Sistema operacional | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Aplicação web | DVWA |
| Ferramenta principal | Medusa |
| Enumeração | Nmap e Enum4linux |
| Virtualização | VirtualBox |
| Rede | Host-only |

**Endereço IP da máquina-alvo:** `192.168.254.129`

---

## 1. Enumeração de serviços

Antes de iniciar qualquer teste de autenticação, é importante identificar os serviços disponíveis na máquina-alvo.

Para isso, foi utilizada a ferramenta Nmap.

### Comando utilizado

```bash
nmap -sV -p 21,22,80,139,445 192.168.254.129
```

### Explicação dos parâmetros

| Parâmetro | Função |
|---|---|
| `nmap` | Executa a ferramenta de varredura. |
| `-sV` | Identifica versões dos serviços. |
| `-p` | Define as portas que serão verificadas. |
| IP | Endereço da máquina-alvo. |

### Portas analisadas

| Porta | Serviço | Finalidade |
|---|---|---|
| 21 | FTP | Transferência de arquivos. |
| 22 | SSH | Acesso remoto seguro. |
| 80 | HTTP | Aplicações e páginas web. |
| 139 | NetBIOS | Comunicação e compartilhamento em redes Windows. |
| 445 | SMB | Compartilhamento de arquivos e recursos. |

---

## 2. Ataque de força bruta em FTP

O FTP (File Transfer Protocol) é um protocolo utilizado para transferência de arquivos entre computadores.

Um dos riscos relacionados ao FTP tradicional é a transmissão de informações sem criptografia, incluindo credenciais de acesso.

### Teste de conexão

Primeiramente, foi verificada a possibilidade de conexão com o serviço:

```bash
ftp 192.168.254.129
```

### Criação de wordlists

Para os testes, foram criadas duas listas:

- `users.txt`: possíveis nomes de usuários.
- `pass.txt`: senhas comuns utilizadas em ambientes de teste.

As wordlists permitem automatizar tentativas de autenticação utilizando diferentes combinações.

### Utilização do Medusa

```bash
medusa -h 192.168.254.129 -U users.txt -P pass.txt -M ftp -t 6
```

### Explicação dos parâmetros

| Parâmetro | Função |
|---|---|
| `medusa` | Inicia a ferramenta. |
| `-h` | Define o endereço do alvo. |
| `-U` | Informa o arquivo com nomes de usuários. |
| `-P` | Informa o arquivo com senhas. |
| `-M ftp` | Seleciona o módulo FTP. |
| `-t 6` | Define até 6 tarefas paralelas. |

### Medidas de prevenção

- Desativar o FTP quando não for necessário.
- Preferir SFTP ou FTPS, conforme a necessidade.
- Utilizar senhas longas e imprevisíveis.
- Implementar bloqueios ou atrasos após tentativas consecutivas.
- Monitorar tentativas de autenticação suspeitas.

---

## 3. Teste de autenticação em formulário web (DVWA)

O DVWA (Damn Vulnerable Web Application) é uma aplicação propositalmente vulnerável, desenvolvida para estudos de segurança da informação.

Neste cenário, o objetivo é compreender como funciona a autenticação de formulários web e como tentativas automatizadas podem explorar senhas fracas.

### Acesso à aplicação

http://192.168.254.129/dvwa/login.php

### Identificação do formulário

O formulário utiliza campos de autenticação, como:

- `username`: nome de usuário.
- `password`: senha.
- `Login`: botão de envio.

### Medusa e o web-form

Para formulários web, foi investigado o módulo `web-form` do Medusa.

A consulta das opções do módulo pode ser realizada com:

```bash
medusa -M web-form -q
```

Alguns parâmetros apresentados pela ferramenta:

| Parâmetro | Função |
|---|---|
| `FORM` | Caminho do formulário. |
| `FORM-DATA` | Dados e método da requisição. |
| `DENY-SIGNAL` | Texto utilizado para identificar uma autenticação negada. |

**Observação:** durante a configuração, foram identificadas diferenças entre os parâmetros utilizados inicialmente e os esperados pelo módulo.

Não foram considerados válidos os resultados apresentados.

### Medidas de prevenção

- Implementar limitação de tentativas de login.
- Utilizar autenticação multifator (MFA).
- Implementar proteção contra automação abusiva.
- Monitorar tentativas consecutivas de autenticação.
- Utilizar tokens CSRF para proteção das requisições.
- Evitar mensagens de erro que revelem informações desnecessárias.

---

## 4. Enumeração SMB

O SMB (Server Message Block) é um protocolo utilizado principalmente para compartilhamento de arquivos, pastas, impressoras e outros recursos em redes.

Quando configurado incorretamente, pode expor informações sobre usuários, compartilhamentos e recursos internos.

### Enumeração com Enum4linux

Para investigar informações disponibilizadas pelo serviço SMB, foi utilizada a ferramenta Enum4linux.

```bash
enum4linux -a 192.168.254.129 | tee enu4_output.txt
```

O resultado é salvo no arquivo `enu4_output.txt`.

Para consultar o conteúdo:

```bash
less enu4_output.txt
```

### Explicação dos parâmetros

| Parâmetro | Função |
|---|---|
| `enum4linux` | Executa a ferramenta de enumeração SMB. |
| `-a` | Solicita um conjunto amplo de informações. |
| `tee` | Exibe e salva a saída. |
| `less` | Permite visualizar o arquivo. |

A enumeração pode revelar nomes de usuários, grupos, compartilhamentos e outras informações que auxiliam na avaliação da exposição do serviço.

---

## 5. Password Spraying em SMB

O password spraying é uma técnica de tentativa de autenticação que utiliza uma senha, ou um pequeno conjunto de senhas, contra vários usuários.

Diferentemente da força bruta tradicional, que costuma testar diversas senhas para uma mesma conta, o password spraying procura identificar contas que utilizam senhas comuns.

### Utilização do Medusa

O módulo `smbnt` é utilizado para testes de autenticação SMB/NTLM.

Exemplo de comando:

```bash
medusa -h 192.168.254.129 -U smb_users.txt -p 'SENHA_DE_TESTE' -M smbnt -t 2
```

### Explicação dos parâmetros

| Parâmetro | Função |
|---|---|
| `-h` | Endereço da máquina-alvo. |
| `-U` | Lista de usuários. |
| `-p` | Uma senha definida para o teste. |
| `-M smbnt` | Seleciona o módulo SMB NTLM. |
| `-t 2` | Define duas tarefas paralelas. |

Para caracterizar um password spraying, a mesma senha de teste deve ser avaliada em diferentes contas, respeitando os limites e bloqueios configurados no laboratório.

### Verificação de compartilhamentos

Também foi estudada a utilização do cliente SMB:

```bash
smbclient -L //192.168.254.129 -U msfadmin
```

Esse comando permite consultar os compartilhamentos disponibilizados pelo servidor, utilizando uma conta de autenticação.

---

## 6. Principais aprendizados

Durante o desenvolvimento deste laboratório, foi possível estudar diferentes etapas de uma auditoria de autenticação.

Os principais aprendizados foram:

1. **Enumeração:** identificar serviços e portas é uma etapa importante antes de qualquer avaliação.
2. **Força bruta:** senhas fracas podem facilitar tentativas automatizadas de autenticação.
3. **Formulários web:** aplicações podem apresentar particularidades, como tokens CSRF e gerenciamento de sessões.
4. **SMB:** serviços de compartilhamento podem revelar informações importantes quando estão mal configurados.
5. **Password spraying:** utilizar senhas comuns em diferentes contas representa um risco para ambientes corporativos.
6. **Mitigação:** controles de acesso, monitoramento, MFA e políticas de senhas ajudam a reduzir esses riscos.

## 7. Conclusão

O desenvolvimento deste projeto permitiu colocar em prática conceitos de segurança da informação utilizando ferramentas presentes no Kali Linux.

A experiência também demonstrou a importância da enumeração, da análise dos serviços disponíveis e da validação dos resultados obtidos durante uma auditoria.

Mais do que identificar possíveis vulnerabilidades, o objetivo foi compreender como elas acontecem e quais medidas podem ser adotadas para reduzir os riscos.

Este laboratório faz parte do meu processo de aprendizado em segurança da informação e do desenvolvimento de conhecimentos práticos na área de cibersegurança.

---

- [Nmap](https://nmap.org/book/)
- [Enum4linux](https://github.com/CiscoCXSecurity/enum4linux)
- [GitHub](https://github.com/)
