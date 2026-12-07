# README
Entrega do Desafio das Aulas de Cibersegurança da Professora | Isadora Ferrão

# 🛡️ Enumeração SMB & Preparação de Wordlists (Metasploitable)

Este repositório documenta a fase de reconhecimento, enumeração de rede e criação de listas de credenciais (*wordlists*) realizadas em um ambiente de laboratório controlado utilizando a máquina alvo **Metasploitable** (`192.168.56.101`).

> **⚠️ Aviso Legal:** Todo o conteúdo e artefatos presentes neste repositório têm fins estritamente educacionais e foram obtidos em um ambiente virtual isolado e autorizado.

---

## 🎯 Informações do Alvo

* **IP do Alvo:** `192.168.56.101`
* **Hostname / NetBIOS:** `METASPLOITABLE 2`
* **Grupo de Trabalho:** `WORKGROUP`
* **Serviço Identificado:** Samba `3.0.20-Debian`
* **Ferramenta de Enumeração:** `enum4linux v0.9.1`

---

## 📂 Estrutura do Repositório

Abaixo está a descrição dos arquivos gerados e utilizados durante a atividade:

| Arquivo | Descrição |
| :--- | :--- |
| `enum4_output.txt` | Saída completa da execução do `enum4linux`, contendo informações de rede, compartilhamentos, políticas de senha e enumeração de usuários via RID cycling. |
| `smb_users.txt` | Lista filtrada com os principais usuários locais válidos identificados via SMB (`user`, `msfadmin`, `service`). |
| `users.txt` | *Wordlist* expandida de nomes de usuários comuns e administrativos para testes de autenticação (`user`, `msfadmin`, `admin`, `root`). |
| `pass.txt` | *Wordlist* básica de senhas fracas e padrões (`123456`, `password`, `qwerty`, `msfadmin`). |
| `senhas_spray.txt` | Lista direcionada de senhas selecionadas para ataques de *Password Spraying* (`password`, `123456`, `Welcome123`, `msfadmin`). |

---

## 🔍 Principais Descobertas da Enumeração (`enum4_output.txt`)

1. **Sessão Nula (Null Session):** O servidor permite conexões anônimas sem usuário ou senha (`username ''`, `password ''`), possibilitando a extração de informações internas.
2. **Compartilhamentos Expotos:**
   * `//192.168.56.101/tmp`: Mapeamento e listagem permitidos (**OK**).
   * `print$`, `opt`, `ADMIN$`: Acesso negado (`DENIED`).
3. **Política de Senhas Fraca:**
   * Comprimento mínimo de senha: `5` caracteres (ou `0` via RPC).
   * Complexidade de senha: **Desabilitada**.
   * Limite de bloqueio de conta (*Lockout Threshold*): **Nenhum** (vulnerável a ataques de força bruta sem bloqueio).
4. **Usuários Mapeados:** Diversas contas de sistema e usuários locais foram enumerados, destacando-se `msfadmin`, `user`, `service` e `root`.

---

## 🚀 Como Utilizar os Arquivos (Exemplo)

Com as *wordlists* estruturadas, é possível realizar testes de validação de credenciais (como *Password Spraying* via CrackMapExec/NetExec ou Hydra) no ambiente de laboratório:

```bash
# Exemplo de Password Spraying no serviço SMB com NetExec / CrackMapExec
crackmapexec smb 192.168.56.101 -u smb_users.txt -p senhas_spray.txt --continue-on-success

🙌 Agradecimentos
Um agradecimento especial à Professora Isadora Ferrão pela orientação, compartilhamento de conhecimento e suporte fundamental no desenvolvimento das práticas de Segurança da Informação e Pentest.
