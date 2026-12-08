# Simulação de Ataques de Força Bruta e Mitigação com Kali Linux e Medusa

> **Aviso Legal:** Este projeto foi desenvolvido exclusivamente para fins educacionais e de auditoria de segurança em um ambiente de laboratório isolado e controlado, nenhuma técnica aqui descrita deve ser utilizada contra sistemas sem autorização explícita.

## Sobre o Projeto
Este repositório documenta o desafio prático proposto pela **DIO (Digital Innovation One)** com o objetivo de explorar, simular e documentar ataques de força bruta (*Brute Force*) e *Password Spraying* utilizando a ferramenta **Medusa** no **Kali Linux** contra ambientes intencionalmente vulneráveis (**Metasploitable 2** e **DVWA**), além de propor medidas efetivas de defesa e mitigação.

---

## Arquitetura do Laboratório

O ambiente foi virtualizado no **Oracle VM VirtualBox** utilizando uma rede isolada (**Host-Only Adapter**) para garantir que todo o tráfego de ataque permanecesse restrito às máquinas virtuais.

| Máquina Virtual | Sistema Operacional | Papel no Cenário | Endereço IP (Exemplo) |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Auditoria e execução dos testes | `192.168.10.21` |
| **Alvo** | Metasploitable 2 | Servidor vulnerável (FTP, Web/DVWA, SMB) | `192.168.10.18` |


##  Reconhecimento Inicial (Nmap)
### Alcançando a Máquina Vulnerável no Metasploitable 2
Antes de iniciar os testes de credenciais, foi realizada uma varredura de portas e serviços ativos no alvo: 

```bash
Comando utilizado:
nmap -sV -p 21,80,139,445 192.168.10.18

Resultados:
Porta 21/tcp: vsftpd 2.3.4 (FTP)

Porta 80/tcp: Apache httpd (Hospedando o DVWA)

Portas 139/445/tcp: Samba smbd (SMB)
```

# Criação das Wordlists

Para otimizar o tempo de execução no laboratório, foram criadas listas personalizadas na pasta /wordlists:
```bash
usuarios.txt
```
Contém usuários padrão e comuns (msfadmin, admin, user, root, service).

Comando: 
```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```
```bash
senhas.txt
```
Contém senhas fracas e padrões (msfadmin, admin, 123456, password, toor)
```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```
# Cenários de Ataque Executados
Força Bruta no Serviço FTP
O protocolo FTP transmite dados em texto claro e, quando mal configurado, permite múltiplas tentativas consecutivas de autenticação sem bloqueio.

Comando utilizado:
```bash
medusa -h 192.168.10.18 -U users.txt -P pass.txt -M ftp -t 4
```

-h: IP do host alvo.

-U -P: Caminhos para as wordlists de usuários e senhas.

-M ftp: Módulo correspondente ao serviço alvo.

-t 4: Define 4 threads simultâneas para agilizar o teste

# Validação:

Após identificar a credencial válida **(msfadmin:msfadmin)**, o acesso foi validado conectando-se diretamente via cliente FTP:
comando: 

`ftp 192.168.10.18`



# Automação de Testes de Força Bruta em Formulário Web (DVWA)

##Passo a Passo da Execução

### Reconhecimento e Mapeamento da Requisição HTTP
Antes de automatizar os testes, foi necessário entender como o formulário de login envia os dados para o servidor:
1. Acesso à página de autenticação em `http://192.168.10.18/dvwa/login/login.php` com o painel de desenvolvedor (*Network*) aberto.
2. Realização de uma tentativa manual de login com credenciais inválidas (`isa` / `123`) para observar o comportamento da aplicação.
3. Identificação dos parâmetros enviados via método **POST** e da mensagem de erro retornada no corpo da página (`Login failed`).

**Parâmetros capturados no Form Data:**

 `username`
 `password`
 `Login=Login`

---

### Criação das Wordlists Personalizadas
No terminal do Kali Linux, foram geradas duas listas simples contendo possíveis usuários e senhas para o teste:

```bash
# Criação da lista de usuários
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt

# Criação da lista de senhas
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```
Execução da Automação com Medusa
Com o endpoint, os parâmetros do formulário e a condição de falha mapeados, foi executado o comando abaixo utilizando o módulo http do Medusa:
```bash
medusa -h 192.168.10.18 -U users.txt -P pass.txt -M http -m PAGE:'/dvwa/login.php' -m FORM:'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login failed' -t 6
```
## Detalhamento das flags utilizadas

-h: Endereço IP do servidor alvo (192.168.10.18).

-U / -P: Arquivos de wordlist de usuários (users.txt) e senhas (pass.txt).

-M http: Módulo HTTP selecionado para testes em aplicações web.

-m PAGE: Caminho relativo da página de login.

-m FORM: Estrutura exata dos parâmetros POST, utilizando os marcadores ^USER^ e ^PASS^ para substituição dinâmica.

-m 'FAIL=...': String utilizada pelo Medusa para identificar quando uma tentativa falhou.

-t 6: Número de threads simultâneas para acelerar os testes.

## Análise dos Resultados e Validação
Durante a execução, o Medusa identificou a combinação válida entre os testes realizados:

Usuário: admin

Senha: password

Nota Técnica (Falsos Positivos): Na saída do terminal, o Medusa exibiu alertas WARNING: Invalid method: PAGE / FORM / FAIL (devido à sintaxe esperada pelo módulo web-form em versões mais recentes do Medusa em contraste com o módulo http genérico). Como resultado, o módulo http validou apenas o código de status HTTP retornado pelo servidor (como o redirecionamento 302 observado na captura de rede), marcando várias combinações como [SUCCESS]. A validação manual no navegador confirmou que admin : password era a credencial legítima, concedendo acesso (You have logged in as 'admin' | Você fez login como 'admin' ).

