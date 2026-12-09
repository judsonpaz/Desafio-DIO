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


#  Reconhecimento Inicial (Nmap)
## Alcançando a Máquina Vulnerável no Metasploitable 2
Antes de iniciar os testes de credenciais, foi realizada uma varredura de portas e serviços ativos no alvo: 

```bash
Comando utilizado:
nmap -sV -p 21,80,139,445 192.168.10.18

Resultados:
Porta 21/tcp: vsftpd 2.3.4 (FTP)

Porta 80/tcp: Apache httpd (Hospedando o DVWA)

Portas 139/445/tcp: Samba smbd (SMB)
```
<img width="1366" height="768" alt="NMAP" src="https://github.com/user-attachments/assets/3f4b08d5-d8a1-4a91-8919-7527a50cda94" />


### Criação das Wordlists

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

### Cenários de Ataque Executados
Força Bruta no Serviço FTP
O protocolo FTP transmite dados em texto claro e, quando mal configurado, permite múltiplas tentativas consecutivas de autenticação sem bloqueio.

Comando utilizado:
```bash
medusa -h 192.168.10.18 -U users.txt -P pass.txt -M ftp -t 4
```

<img width="1366" height="768" alt="Wordlists" src="https://github.com/user-attachments/assets/408f9d82-4301-432f-9ca1-ff3ae59eb631" />

<img width="1366" height="768" alt="msfadmin" src="https://github.com/user-attachments/assets/c4e98cd2-347b-4d71-99b9-e7a3d72c5735" />

-h: IP do host alvo.

-U -P: Caminhos para as wordlists de usuários e senhas.

-M ftp: Módulo correspondente ao serviço alvo.

-t 4: Define 4 threads simultâneas para agilizar o teste

### Validação:

Após identificar a credencial válida **(msfadmin:msfadmin)**, o acesso foi validado conectando-se diretamente via cliente FTP:
comando: 

`ftp 192.168.10.18`

<img width="1366" height="768" alt="Validacao ftp" src="https://github.com/user-attachments/assets/74f62479-7861-4200-91f9-e496a84ea425" />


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

<img width="888" height="768" alt="desenvolverdor aberto" src="https://github.com/user-attachments/assets/5afcd859-16b4-4fae-93e6-816a9b39776b" />

<img width="1366" height="768" alt="Failed" src="https://github.com/user-attachments/assets/cf7f7340-21fc-4893-8952-039494629bda" />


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

<img width="1366" height="768" alt="comando e List DVWA" src="https://github.com/user-attachments/assets/aa112242-9b7a-486f-8bbe-85fd0a6bf5a2" />


### Detalhamento das flags utilizadas

-h: Endereço IP do servidor alvo (192.168.10.18).

-U / -P: Arquivos de wordlist de usuários (users.txt) e senhas (pass.txt).

-M http: Módulo HTTP selecionado para testes em aplicações web.

-m PAGE: Caminho relativo da página de login.

-m FORM: Estrutura exata dos parâmetros POST, utilizando os marcadores ^USER^ e ^PASS^ para substituição dinâmica.

-m 'FAIL=...': String utilizada pelo Medusa para identificar quando uma tentativa falhou.

-t 6: Número de threads simultâneas para acelerar os testes.

### Análise dos Resultados e Validação
Durante a execução, o Medusa identificou a combinação válida entre os testes realizados:

Usuário: admin

Senha: password

Nota Técnica (Falsos Positivos): Na saída do terminal, o Medusa exibiu alertas WARNING: Invalid method: PAGE / FORM / FAIL (devido à sintaxe esperada pelo módulo web-form em versões mais recentes do Medusa em contraste com o módulo http genérico). Como resultado, o módulo http validou apenas o código de status HTTP retornado pelo servidor (como o redirecionamento 302 observado na captura de rede), marcando várias combinações como [SUCCESS]. A validação manual no navegador confirmou que admin : password era a credencial legítima, concedendo acesso (You have logged in as 'admin' | Você fez login como 'admin' ).

<img width="1366" height="768" alt="Senha login php" src="https://github.com/user-attachments/assets/0b1c4f0e-670a-4201-88de-2d721ca855ca" />

<img width="1366" height="768" alt="sucesso  login" src="https://github.com/user-attachments/assets/6a963c00-c9a0-4406-ae88-65cf946ccb21" />


# Enumeração e Password Spraying em SMB
O protocolo **SMB (Server Message Block)** é amplamente utilizado em redes corporativas para compartilhamento de arquivos e impressoras. Diferente do ataque de força bruta tradicional (que testa várias senhas contra um único usuário), aqui aplicamos o **Password Spraying** — técnica que testa uma única senha comum contra uma lista de vários usuários para evitar o bloqueio de contas (*Account Lockout*).

### Passo 1: Reconhecimento e Enumeração de Usuários
Em ambientes corporativos, testar várias senhas para um único usuário bloqueia a conta rapidamente. A técnica de Password Spraying contorna isso testando uma única senha comum contra vários usuários de uma vez.

`enum4linux -a 192.168.10.18 | tee enum4_output.txt`  (grava a saída do comando em um arquivo)

Depois de rodar esse comando, podemos abrir o arquivo txt com outro comando:
`less enum4_output.txt`

### Resultado da enumeração:

A ferramenta identificou usuários válidos do sistema (como msfadmin, user, service, postgres, root), que foram salvos no arquivo `smb_users.txt` criado com comando `echo -e "user\nmsfadmin\nservice" > smb_users.txt

### Passo 2: Execução do Password Spraying com Medusa
Com a lista de usuários reais pronta, criamos agora a lista de senhas spray com comando `echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt`, após criar executamos o Medusa utilizando o módulo smbnt para testar senhas padrão em todas as contas simultaneamente.

### Comando utilizado:
`medusa -h 192.168.10.18 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T50`

<img width="1366" height="768" alt="enun linux" src="https://github.com/user-attachments/assets/0560ab81-e953-48cf-9c7c-13dc91fe1270" />

<img width="1366" height="768" alt="Enun4" src="https://github.com/user-attachments/assets/a874da22-6b15-440f-afce-e0ace877d209" />

<img width="1366" height="768" alt="usuários spray" src="https://github.com/user-attachments/assets/798760e7-66b4-439d-8e55-7a87ca039065" />

<img width="1366" height="743" alt="senha spray" src="https://github.com/user-attachments/assets/2ca9d232-41bd-434f-8839-3dfe8197815e" />




-h: IP do servidor alvo (Metasploitable 2).

-U: Wordlist contendo os usuários enumerados na etapa anterior.

-P: Senhas a serem testadas contra todos os usuários da lista.

-M smbnt: Módulo do Medusa para autenticação em serviços SMB/Windows.

-t 2: Executa 4 threads paralelas.

-T 50: Até 50 hosts em paralelo

### Validação de Acesso aos Compartilhamentos
Após o Medusa retornar [SUCCESS] para a conta msfadmin, validamos o acesso listando os diretórios compartilhados e conectando a um deles com o smbclient com comando:
`smbclient -L //192.168.10.18 -U msfadmin`

<img width="1366" height="768" alt="smb" src="https://github.com/user-attachments/assets/50caa08e-d863-430c-979f-6c62319f3a8d" />


# Recomendações de Mitigação e Defesa
Com base nas vulnerabilidades exploradas, as seguintes contramedidas devem ser aplicadas em ambientes de produção:

- Política de Senhas Fortes: Exigir senhas complexas (mínimo de 12 caracteres, combinando letras maiúsculas, minúsculas, números e símbolos) e bloquear senhas comuns ou vazadas.

- Bloqueio de Conta (Account Lockout) e Rate Limiting: Configurar o bloqueio temporário após um número limite de tentativas falhas (ex.: 5 tentativas) e aplicar atrasos progressivos (throttling) nas respostas de autenticação.

- Autenticação Multifator (MFA): Implementar MFA em serviços web, VPNs e acessos administrativos, tornando credenciais comprometidas insuficientes para o acesso.

- Substituição de Protocolos Inseguros: Desativar o FTP tradicional em favor de SFTP ou FTPS, que garantem criptografia em trânsito.

- Monitoramento e Prevenção de Intrusão (IDS/IPS): Utilizar ferramentas como Fail2Ban para banir automaticamente endereços IP que apresentem comportamento anômalo de múltiplas falhas de login nos logs.

- Hardening de SMB: Desabilitar versões obsoletas do protocolo (SMBv1), restringir a enumeração anônima de usuários e limitar o acesso às portas 139/445 apenas às sub-redes autorizadas via firewall.

# Conclusão e Aprendizados
A prática demonstrou na prática como serviços mal configurados e senhas previsíveis expõem sistemas inteiros ao comprometimento. Além do domínio técnico das ferramentas de auditoria (Nmap, Medusa, Enum4linux), o exercício reforçou a importância da defesa em profundidade e do monitoramento contínuo de logs.
