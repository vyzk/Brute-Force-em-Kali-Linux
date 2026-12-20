# 🔐 Laboratório de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio de código da **DIO (Digital Innovation One)**, com o objetivo de simular e documentar ataques de força bruta em um ambiente **100% controlado e isolado**, utilizando **Kali Linux**, **Medusa**, **Metasploitable2** e **DVWA**.

> ⚠️ **Aviso legal e ético**
> Todos os testes descritos neste repositório foram realizados **exclusivamente em máquinas virtuais próprias**, isoladas em rede *host-only*, sem acesso à internet ou a qualquer rede de terceiros. As técnicas aqui documentadas têm finalidade **educacional** e **não devem ser aplicadas contra sistemas sem autorização explícita e por escrito**. Realizar ataques de força bruta contra sistemas de terceiros é crime previsto na Lei nº 12.737/2012 (Lei Carolina Dieckmann) e no Computer Fraud and Abuse Act (EUA), entre outras legislações.

---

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

> 💡 No *password spraying*, geralmente se usa **1 ou 2 senhas fixas** (`-p`) contra **muitos usuários** (`-U`), de forma espaçada no tempo, simulando o comportamento usado por atacantes reais para evitar políticas de bloqueio de conta (*account lockout*).

---

## 📂 Wordlists utilizadas

Disponíveis na pasta [`/wordlists`](./wordlists):

- `usuarios.txt` — usuários comuns/padrão testados
- `senhas.txt` — senhas fracas e padrões comuns

> As wordlists aqui são propositalmente pequenas e didáticas. Em pentests reais, listas como `rockyou.txt` (nativa do Kali, em `/usr/share/wordlists/`) são utilizadas, sempre dentro do escopo autorizado.

---

## ✅ Resultados e validação de acesso

- **FTP:** acesso validado com sucesso usando credencial padrão não alterada.
- **DVWA (nível Low):** automação do formulário web obteve sucesso em todas as tentativas, sem qualquer bloqueio.
- **DVWA (nível High):** a exigência de token CSRF e atraso de resposta tornou o ataque significativamente mais lento e detectável.
- **SMB:** enumeração de usuários bem-sucedida; *password spraying* identificou ao menos uma conta com senha fraca reutilizada.

> Capturas de tela dos testes (quando aplicável) estão organizadas em [`/images`](./images).

---

## 🛡️ Medidas de mitigação recomendadas

| Vetor | Risco identificado | Recomendação |
|---|---|---|
| FTP | Credenciais padrão, serviço com versão vulnerável | Trocar credenciais padrão, atualizar o serviço, desabilitar FTP em favor de SFTP/FTPS |
| Aplicações Web (DVWA) | Ausência de *rate limiting* e CAPTCHA | Implementar bloqueio progressivo (*account lockout*), CAPTCHA após N tentativas, MFA |
| Geral (Web) | Tokens CSRF ausentes/fracos | Exigir e validar tokens CSRF únicos por sessão/requisição |
| SMB | Enumeração de usuários exposta | Restringir *null sessions*, desabilitar enumeração anônima, segmentar a rede |
| Todos os serviços | Reutilização de senhas fracas | Políticas de senha forte, MFA, monitoramento de tentativas de login (SIEM/IDS) |
| Rede | Falta de monitoramento | Implementar IDS/IPS (ex.: Snort, Suricata) para detectar padrões de força bruta |

---

## 📚 Aprendizados

- Força bruta "tradicional" (muitas senhas, um usuário) e *password spraying* (poucas senhas, muitos usuários) atendem a objetivos diferentes e exigem detecções diferentes.
- Pequenas mitigações (delay, CAPTCHA, CSRF) aumentam bastante o custo de um ataque automatizado, mesmo sem eliminá-lo por completo.
- A enumeração prévia (Nmap, enum4linux) é tão importante quanto o ataque de força bruta em si — atacar "às cegas" é ineficiente.
- Ambientes como Metasploitable2 e DVWA são ferramentas valiosas para treinar conceitos de segurança ofensiva e defensiva de forma segura e legal.

---

## 🔗 Referências

- [Kali Linux – Site Oficial](https://www.kali.org/)
- [DVWA – Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa – Documentação oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap – Manual Oficial](https://nmap.org/book/)
- [Metasploitable2 – Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)

---

**Autor:** _[seu nome aqui]_
**Projeto desenvolvido como parte do bootcamp/trilha de segurança da [DIO - Digital Innovation One](https://www.dio.me/)_
