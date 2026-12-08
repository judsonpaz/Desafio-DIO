# Simulação de Ataques de Força Bruta e Mitigação com Kali Linux e Medusa
# Desafio DIO

> **Aviso Legal (Disclaimer):** Este projeto foi desenvolvido exclusivamente para fins educacionais e de auditoria de segurança em um ambiente de laboratório isolado e controlado. Nenhuma técnica aqui descrita deve ser utilizada contra sistemas sem autorização explícita.

## Sobre o Projeto
Este repositório documenta o desafio prático proposto pela **DIO (Digital Innovation One)** com o objetivo de explorar, simular e documentar ataques de força bruta (*Brute Force*) e *Password Spraying* utilizando a ferramenta **Medusa** no **Kali Linux** contra ambientes intencionalmente vulneráveis (**Metasploitable 2** e **DVWA**), além de propor medidas efetivas de defesa e mitigação.

---

## Arquitetura do Laboratório

O ambiente foi virtualizado no **Oracle VM VirtualBox** utilizando uma rede isolada (**Host-Only Adapter**) para garantir que todo o tráfego de ataque permanecesse restrito às máquinas virtuais.

| Máquina Virtual | Sistema Operacional | Papel no Cenário | Endereço IP (Exemplo) |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Auditoria e execução dos testes | `192.168.56.101` |
| **Alvo** | Metasploitable 2 | Servidor vulnerável (FTP, Web/DVWA, SMB) | `192.168.56.102` |

###  Reconhecimento Inicial (Nmap)
Antes de iniciar os testes de credenciais, foi realizada uma varredura de portas e serviços ativos no alvo:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
