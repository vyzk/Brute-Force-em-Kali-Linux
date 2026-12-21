## 📑 Sumário

1. [Objetivo](#-objetivo)
2. [Arquitetura do laboratório](#-arquitetura-do-laboratório)
3. [Preparação do ambiente](#-preparação-do-ambiente)
4. [Reconhecimento com Nmap](#-reconhecimento-com-nmap)
5. [Cenário 1 — Força bruta em FTP com Medusa](#-cenário-1--força-bruta-em-ftp-com-medusa)
6. [Cenário 2 — Automação de login no DVWA](#-cenário-2--automação-de-login-no-dvwa)
7. [Cenário 3 — Password Spraying em SMB](#-cenário-3--password-spraying-em-smb)
8. [Wordlists utilizadas](#-wordlists-utilizadas)
9. [Resultados e validação de acesso](#-resultados-e-validação-de-acesso)
10. [Medidas de mitigação recomendadas](#-medidas-de-mitigação-recomendadas)
11. [Aprendizados](#-aprendizados)
12. [Referências](#-referências)

---

## 🎯 Objetivo

Compreender, na prática, como funcionam ataques de força bruta e *password spraying* contra serviços comuns (FTP, aplicação Web e SMB), utilizando o **Kali Linux** como máquina atacante e a ferramenta **Medusa** como principal motor de ataque, contra alvos deliberadamente vulneráveis (**Metasploitable2** e **DVWA**). Ao final, propor contramedidas realistas para cada cenário.

---

## 🖥️ Arquitetura do laboratório

| Máquina | Função | IP (exemplo) | Rede |
|---|---|---|---|
| Kali Linux | Atacante | 192.168.56.10 | Host-only (VirtualBox) |
| Metasploitable2 | Alvo (FTP, SMB, DVWA) | 192.168.56.20 | Host-only (VirtualBox) |

- **Hipervisor:** VirtualBox
- **Modo de rede:** *Host-only Adapter* — garante que o tráfego de ataque **nunca saia para a internet ou para a rede local real**.
- **Credenciais padrão do Metasploitable2** usadas apenas como baseline de comparação (`msfadmin:msfadmin`), nunca reveladas de antemão durante os testes de força bruta — a wordlist foi testada "às cegas", como em um pentest real.

```
┌────────────────┐        Rede Host-Only        ┌────────────────────┐
│  Kali Linux    │  192.168.56.0/24 (isolada)    │  Metasploitable2   │
│  192.168.56.10 │ <----------------------------> │  192.168.56.20     │
│  (Medusa/Nmap) │                                │  FTP / SMB / DVWA  │
└────────────────┘                                └────────────────────┘
```

---

## ⚙️ Preparação do ambiente

1. Baixar as imagens oficiais:
   - Kali Linux: https://www.kali.org/get-kali/
   - Metasploitable2: repositório oficial Rapid7 / SourceForge
   - DVWA: http://www.dvwa.co.uk/ (ou já incluso no Metasploitable2/Bee-box)
2. Criar as duas VMs no VirtualBox.
3. Configurar uma **Rede Interna / Host-only** em ambas as VMs (nunca "Bridge" ou "NAT" em laboratórios de ataque).
4. Confirmar conectividade:

```bash
ping -c 3 192.168.56.20
```

5. No Metasploitable2, confirmar os IPs com:

```bash
ifconfig
```

---

## 🔎 Reconhecimento com Nmap

Antes de qualquer ataque, foi feito um levantamento de portas e serviços ativos no alvo:

```bash
nmap -sS -sV -p- 192.168.56.20
```

Principais serviços identificados (ambiente padrão do Metasploitable2):

| Porta | Serviço | Observação |
|---|---|---|
| 21 | FTP (vsftpd 2.3.4) | Versão com backdoor conhecido (CVE-2011-2523) |
| 22 | SSH | |
| 80 | HTTP (Apache/DVWA) | Aplicação web vulnerável |
| 139/445 | SMB (Samba) | Compartilhamentos e usuários do sistema |

---

## 🐍 Cenário 1 — Força bruta em FTP com Medusa

**Objetivo:** validar se o serviço FTP aceita credenciais fracas/padrão.

```bash
medusa -h 192.168.56.20 \
       -U wordlists/usuarios.txt \
       -P wordlists/senhas.txt \
       -M ftp \
       -t 4 \
       -f
```

Parâmetros utilizados:

- `-h` → host alvo
- `-U` / `-P` → wordlists de usuários e senhas
- `-M ftp` → módulo do protocolo FTP
- `-t 4` → 4 threads paralelas (evita sobrecarregar o serviço)
- `-f` → interrompe assim que encontrar a primeira credencial válida

**Resultado esperado/observado:** credencial `msfadmin:msfadmin` validada com sucesso, confirmando a fragilidade de credenciais padrão não alteradas após a instalação.

---

## 🌐 Cenário 2 — Automação de login no DVWA

O DVWA possui um módulo específico chamado **Brute Force**, com três níveis de segurança (*low, medium, high*), ideal para observar como mitigações impactam a eficácia do ataque.

### Opção A — Medusa com módulo `http`

```bash
medusa -h 192.168.56.20 \
       -U wordlists/usuarios.txt \
       -P wordlists/senhas.txt \
       -M http \
       -m DIR:/dvwa/vulnerabilities/brute \
       -m FORM:"username=^USER^&password=^PASS^&Login=Login" \
       -t 4
```

### Opção B — Script Python próprio (`scripts/dvwa_bruteforce.py`)

Para entender o funcionamento por trás das ferramentas automatizadas, foi desenvolvido um script Python que:

1. Faz login na página e captura o **token CSRF** (`user_token`) exigido pelo DVWA;
2. Envia requisições `POST` com cada combinação usuário/senha;
3. Identifica sucesso/falha analisando a resposta HTML (`"Login failed"`).

```bash
cd scripts
python3 dvwa_bruteforce.py
```

**Observações por nível de segurança do DVWA:**

| Nível | Comportamento observado |
|---|---|
| Low | Nenhuma proteção — força bruta tem 100% de eficácia |
| Medium | Pequeno delay via `sleep()` — ataque mais lento, mas ainda viável |
| High | Token CSRF + tempo de espera — exige adaptação do script/ferramenta |

---

## 🪟 Cenário 3 — Password Spraying em SMB com enumeração de usuários

**Enumeração de usuários via SMB:**

```bash
enum4linux -U 192.168.56.20
```

ou, com ferramentas mais modernas:

```bash
crackmapexec smb 192.168.56.20 --users
```

Com a lista de usuários reais do sistema em mãos, foi aplicada a técnica de **password spraying** — testar **poucas senhas comuns contra muitos usuários**, ao invés de muitas senhas contra um único usuário. Essa abordagem reduz o risco de bloqueio de conta por excesso de tentativas:

```bash
medusa -h 192.168.56.20 \
       -U wordlists/usuarios_smb.txt \
       -p "senha123" \
       -M smbnt \
       -t 1
```



---

## 📂 Wordlists utilizadas

Disponíveis na pasta [`/wordlists`](./wordlists):

- `usuarios.txt` — usuários comuns/padrão testados
- `senhas.txt` — senhas fracas e padrões comuns

