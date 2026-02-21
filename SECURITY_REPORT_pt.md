# WDSAPP — Relatório de Vulnerabilidades & Correções de Segurança

> **Análise Comparativa:** `wdsapp` (original) vs `wdsapp_fixed` (corrigido)

---

## Visão Geral

| | Projeto Original | Projeto Corrigido |
|---|---|---|
| **Stack** | PHP + MySQL (PDO) + AdminLTE | PHP + MySQL (PDO) + AdminLTE |
| **Vulnerabilidades encontradas** | 9 | — |
| **Totalmente corrigidas** | — | 1 |
| **Parcialmente corrigidas** | — | 1 |
| **Pendentes** | — | 7 |

### Resumo das Vulnerabilidades

| # | Vulnerabilidade | Severidade | Status |
|---|---|:---:|:---:|
| 1 | Execução Remota de Código via Backdoor | 🔴 Crítico | ⚠️ Pendente |
| 2 | SQL Injection — Autenticação de Usuários | 🔴 Crítico | ⚠️ Pendente |
| 3 | SQL Injection — Autenticação de Clientes | 🔴 Crítico | 🟠 Parcial |
| 4 | XML External Entity (XXE) Injection | 🔴 Crítico | ⚠️ Pendente |
| 5 | Path Traversal via Leitura de Arquivo | 🟠 Alto | ⚠️ Pendente |
| 6 | Command Injection via Deleção de Log | 🟠 Alto | ⚠️ Pendente |
| 7 | Exposição de Informações do Servidor | 🟠 Alto | ⚠️ Pendente |
| 8 | Sanitização Insuficiente de Input | 🟡 Médio | ✅ Corrigido |
| 9 | Open Redirect via Parâmetro GET | 🟡 Médio | ⚠️ Pendente |

---

## Vulnerabilidades Detalhadas

---

### 1. Execução Remota de Código (RCE) via Backdoor

**Severidade:** 🔴 Crítico  
**Status:** ⚠️ Pendente

#### Descrição

Um arquivo de web shell foi encontrado no diretório de importação, capaz de executar comandos arbitrários do sistema operacional passados via parâmetro GET. Qualquer pessoa que descubra a URL pode executar comandos no servidor com os privilégios do processo PHP.

#### Impacto

- Execução de comandos arbitrários no servidor
- Exfiltração de dados sensíveis, incluindo credenciais do banco de dados
- Instalação de malware, ransomware ou agente C2
- Tomada total do servidor via privilege escalation

#### Conceitos Técnicos

- **RCE — Remote Code Execution:** execução remota de código arbitrário no servidor
- **Web Shell:** script malicioso que fornece interface de comandos ao atacante via HTTP
- **OWASP A03:2021 — Injection**

#### Correção Recomendada

Remover o arquivo imediatamente e auditar todos os arquivos PHP em busca de funções perigosas (`system`, `exec`, `shell_exec`, `passthru`).

---

### 2. SQL Injection — Autenticação de Usuários (Admin)

**Severidade:** 🔴 Crítico  
**Status:** ⚠️ Pendente

#### Descrição

A função `authUser()` constrói queries SQL via **concatenação direta de strings** sem nenhuma sanitização ou uso de prepared statements. Um atacante pode manipular os campos de e-mail ou senha para alterar a lógica da query e obter acesso administrativo sem credenciais válidas.

#### Exemplo de Ataque

Payload inserido no campo e-mail:
```
' OR '1'='1' --
```

Query resultante (retorna todos os usuários, bypass de autenticação):
```sql
SELECT * FROM users WHERE email = '' OR '1'='1' -- ' AND senha = '...'
```

#### Impacto

- Bypass de autenticação — acesso admin sem conhecer credenciais
- Extração de dados do banco via UNION-based ou Error-based SQLi
- Modificação ou exclusão de registros no banco de dados

#### Conceitos Técnicos

- **SQL Injection:** inserção de código SQL malicioso em queries via entrada não sanitizada
- **Prepared Statements / Parameterized Queries:** mecanismo seguro que separa código de dados
- **OWASP A03:2021 — Injection**

#### Correção Recomendada

Substituir todas as queries com concatenação de strings por Prepared Statements PDO com binding de parâmetros.

---

### 3. SQL Injection — Autenticação de Clientes

**Severidade:** 🔴 Crítico  
**Status:** 🟠 Parcial

#### Descrição

A função `clientAuth()` sofre do mesmo problema de SQL Injection que `authUser()`. A versão corrigida aplicou uma solução parcial problemática: um `return` prematuro que interrompe a execução antes da query ser rodada — efetivamente **desabilitando a autenticação** ao invés de corrigi-la (dead code / código inacessível).

#### Conceitos Técnicos

- **Dead Code / Unreachable Code:** código que nunca é executado após um `return`
- **Security by Accident:** mitigação acidental que não resolve a causa raiz
- **Prepared Statements:** abordagem correta para eliminar SQL Injection definitivamente

#### Correção Recomendada

Substituir a função vulnerável por uma implementação com Prepared Statements PDO.

> ⚠️ **Atenção:** a autenticação de clientes está **quebrada** na versão corrigida — o login retorna a string SQL em vez do resultado da consulta.

---

### 4. XML External Entity (XXE) Injection

**Severidade:** 🔴 Crítico  
**Status:** ⚠️ Pendente

#### Descrição

O sistema permite upload e processamento de arquivos XML sem **desabilitar o processamento de entidades externas (DTD)**. Um arquivo XML malicioso pode forçar o servidor a ler arquivos locais do sistema, fazer requisições HTTP internas (SSRF) ou causar Denial of Service.

#### Exemplo de Ataque

Um arquivo de prova de conceito foi incluído no repositório demonstrando como um atacante poderia ler `/etc/passwd` declarando uma entidade externa apontando para um caminho de arquivo local.

#### Impacto

- Leitura de arquivos sensíveis do servidor (arquivos de config, `.env`, arquivos do sistema)
- **SSRF** — Server-Side Request Forgery: requisições a serviços internos da rede
- **Billion Laughs Attack** — DoS via expansão exponencial de entidades aninhadas

#### Conceitos Técnicos

- **XXE — XML External Entity:** entidades XML que referenciam recursos externos ao documento
- **DTD — Document Type Definition:** esquema de validação XML que permite declarar entidades
- **SSRF — Server-Side Request Forgery:** forçar o servidor a fazer requisições arbitrárias
- **OWASP A05:2021 — Security Misconfiguration**

#### Correção Recomendada

Desabilitar o carregamento de entidades externas e usar flags seguras (`LIBXML_NONET | LIBXML_NOERR`) ao fazer parse do XML. Remover o arquivo de PoC do repositório.

---

### 5. Path Traversal via Leitura de Arquivo

**Severidade:** 🟠 Alto  
**Status:** ⚠️ Pendente

#### Descrição

Um parâmetro GET é passado diretamente para `file_get_contents()` sem nenhuma validação ou normalização de caminho. Um usuário autenticado pode usar sequências `../` para navegar no sistema de arquivos e ler arquivos fora do diretório `log/` permitido.

#### Exemplos de Ataque

```
# Ler credenciais do banco de dados
?log=../config/config.php

# Ler arquivo de senhas do sistema Linux
?log=../../../../etc/passwd
```

#### Conceitos Técnicos

- **Path Traversal / Directory Traversal:** navegação fora do diretório permitido via `../`
- **Local File Inclusion (LFI):** leitura de arquivos locais arbitrários do servidor
- **OWASP A01:2021 — Broken Access Control**

#### Correção Recomendada

Resolver o caminho real com `realpath()` e validar que ele começa com o caminho do diretório permitido antes de ler o arquivo.

---

### 6. Command Injection via Deleção de Log

**Severidade:** 🟠 Alto  
**Status:** ⚠️ Pendente

#### Descrição

O endpoint de deleção de logs recebe dados em base64 via POST, decodifica e passa diretamente para `system()` sem sanitização. Um atacante pode injetar comandos adicionais usando metacaracteres de shell (`;`, `|`, `&&`) após o caminho do arquivo.

#### Conceitos Técnicos

- **Command Injection:** injeção de comandos do SO via entrada não sanitizada
- **Shell Metacharacters:** `;` `|` `&&` `||` que encadeiam ou condicionam comandos
- **Base64 não é segurança:** codificação em base64 não protege contra injeções
- **OWASP A03:2021 — Injection**

#### Correção Recomendada

Substituir `system("rm ...")` pela função nativa `unlink()` do PHP combinada com validação de caminho via `realpath()`. Nunca usar comandos de shell para operações com arquivos.

---

### 7. Exposição de Informações do Servidor

**Severidade:** 🟠 Alto  
**Status:** ⚠️ Pendente

#### Descrição

Um arquivo `phpinfo.php` está publicamente acessível, exibindo um inventário completo do servidor incluindo versão do PHP, extensões ativas, configurações de segurança, caminhos absolutos do sistema de arquivos e variáveis de ambiente.

#### Impacto

- **Information Disclosure:** exposição de arquitetura interna, versões e configurações
- Facilita ataques direcionados explorando CVEs de versões específicas
- Revela caminhos absolutos do servidor
- Expõe configurações de segurança úteis para calibrar exploits

#### Conceitos Técnicos

- **Information Disclosure / Information Leakage:** vazamento de informações sensíveis do ambiente
- **Attack Surface:** superfície de ataque ampliada ao expor detalhes do ambiente
- **OWASP A05:2021 — Security Misconfiguration**

#### Correção Recomendada

Remover o arquivo imediatamente de todos os ambientes. O `phpinfo()` deve ser usado apenas pontualmente em ambientes de desenvolvimento locais não expostos.

---

### 8. Sanitização Insuficiente de Input — Campo Senha (Cliente)

**Severidade:** 🟡 Médio  
**Status:** ✅ Corrigido

#### Descrição

A versão original não aplicava nenhuma sanitização sobre o campo de senha antes de enviá-lo para autenticação. A versão corrigida adicionou um `preg_replace` que remove caracteres fora de um conjunto permitido (allowlist), reduzindo o risco de injeção de caracteres maliciosos.

#### Correção Aplicada

```php
$password = preg_replace('/[^A-Za-z0-9\-!@#$%]/', '', $password);
```

#### Conceitos Técnicos

- **Input Sanitization:** remoção de caracteres perigosos da entrada do usuário
- **Allowlist vs Denylist:** a correção usa allowlist (define o que é permitido) — abordagem mais segura
- **Defense in Depth:** múltiplas camadas de proteção independentes

> ⚠️ **Observação:** esta correção é uma **camada adicional de defesa** válida, mas **não elimina** a vulnerabilidade de SQL Injection subjacente em `clientAuth()`. A solução definitiva requer Prepared Statements.

---

### 9. Open Redirect via Parâmetro GET

**Severidade:** 🟡 Médio  
**Status:** ⚠️ Pendente

#### Descrição

Um parâmetro GET é utilizado como destino de redirecionamento via `header()` sem qualquer validação de domínio ou formato. Um atacante pode criar links com aparência legítima que redirecionam para sites maliciosos.

#### Exemplo de Ataque

```
# Link que parece legítimo mas leva para phishing
https://dominio-alvo.com/view_api.php?next=https://evil.com/pagina-phishing
```

#### Conceitos Técnicos

- **Open Redirect:** redirecionamento para URL arbitrária sem validação do destino
- **Phishing:** uso do redirecionamento para enganar usuários com URLs aparentemente legítimas
- **OWASP A01:2021 — Broken Access Control**

#### Correção Recomendada

Fazer parse da URL de destino com `parse_url()` e validar que o host corresponde ao domínio da própria aplicação antes de redirecionar. Permitir apenas URLs relativas ou do mesmo domínio.

---

## Vulnerabilidades Estruturais Adicionais

### Credenciais Hardcoded

As credenciais do banco de dados estão armazenadas diretamente no código-fonte. Credenciais nunca devem ser commitadas no controle de versão. Migrar para variáveis de ambiente com um arquivo `.env` usando uma biblioteca como `vlucas/phpdotenv`, ou usar um gerenciador de segredos dedicado.

---

### Ausência de Proteção CSRF

Formulários de autenticação e ações críticas (criar, editar, deletar) não implementam tokens CSRF. Um site malicioso pode induzir usuários autenticados a executar ações indesejadas sem seu consentimento. Gerar e validar um token único por sessão em todos os formulários POST.

---

### Ausência de Rate Limiting

Os endpoints de autenticação não limitam tentativas de login, tornando-os vulneráveis a ataques de **força bruta** e **credential stuffing**. Implementar bloqueio temporário após N tentativas falhas ou utilizar ferramentas como fail2ban.

---

### Session Fixation

O ID de sessão não é regenerado após login bem-sucedido. Adicionar `session_regenerate_id(true)` imediatamente após confirmar autenticação válida para prevenir ataques de Session Fixation.

---

### robots.txt Revelando Estrutura Interna

O arquivo `robots.txt` lista explicitamente diretórios internos, fornecendo um mapa da estrutura da aplicação para atacantes. O `robots.txt` não oferece proteção — apenas informa. Remover referências a diretórios sensíveis.

---

## Plano de Ação

### 🔴 Prioridade 1 — Crítico (Imediato, antes de qualquer deploy em produção)

- [ ] Remover arquivo de web shell do servidor e do histórico do repositório
- [ ] Substituir **todas** as queries por Prepared Statements com bind de parâmetros
- [ ] Desabilitar processamento de entidades externas no parser XML
- [ ] Remover arquivo de exposição de informações do servidor de todos os ambientes expostos
- [ ] Remover arquivo de PoC de XXE do repositório

### 🟠 Prioridade 2 — Alto (Curto Prazo)

- [ ] Adicionar validação de caminho com `realpath()` antes de operações de leitura de arquivo
- [ ] Substituir deleção de arquivo via shell por `unlink()` com validação de caminho
- [ ] Validar domínio de destino antes de qualquer chamada `header("Location: ...")`

### 🟡 Prioridade 3 — Estrutural (Médio Prazo)

- [ ] Migrar credenciais para variáveis de ambiente (`.env`)
- [ ] Implementar tokens CSRF em todos os formulários
- [ ] Adicionar rate limiting nos endpoints de autenticação
- [ ] Chamar `session_regenerate_id(true)` após login bem-sucedido
- [ ] Revisar `robots.txt` removendo referências a diretórios internos
- [ ] Corrigir `clientAuth()` com Prepared Statements (função está quebrada na versão corrigida)

---

*Gerado por análise estática comparativa de código — WDSAPP Security Review*
