# CHANGELOG — Estudo de Segurança WDSAPP

> Histórico de versões e correções de segurança aplicadas à aplicação.  
> Cada entrada corresponde a um commit no repositório privado de código-fonte.

---

## Como usar este arquivo

A cada nova versão enviada ao Git, adicione uma entrada no topo deste arquivo seguindo o template abaixo:

```
## [vX.X] — Descrição curta
**Commit:** `hash`

### ✅ Corrigido
- Descrição da vulnerabilidade corrigida e como foi resolvida

### 🟠 Parcialmente Corrigido
- Descrição do que foi feito e o que ainda precisa ser endereçado

### ⚠️ Pendente
- Categorias de vulnerabilidades ainda não endereçadas nesta versão

### 📝 Observações
- Notas técnicas, decisões de implementação, limitações conhecidas
```

---

## Versões

---

## [v0.2] — Correções Parciais de Segurança
**Commit:** *(preencher com o hash do commit)*

### ✅ Corrigido
- **[Médio] Sanitização de Input — campo senha**  
  Adicionado `preg_replace` com allowlist de caracteres no campo senha antes do envio para autenticação, removendo caracteres fora do conjunto permitido. Reduz a superfície de ataque para injeções neste campo.

### 🟠 Parcialmente Corrigido
- **[Crítico] SQL Injection — Autenticação de Clientes**  
  Aplicada mitigação que impede a execução da query vulnerável. Porém, a abordagem adotada introduziu um efeito colateral que quebrou completamente o fluxo de login de clientes (dead code). A causa raiz — ausência de Prepared Statements — ainda não foi endereçada e requer correção definitiva na próxima versão.

### ⚠️ Pendente
- 3 vulnerabilidades críticas de Injection
- 2 vulnerabilidades de alto risco relacionadas a manipulação de arquivos
- Exposição de informações do servidor
- Redirecionamento não validado
- Problemas estruturais: credenciais hardcoded, ausência de proteção CSRF, rate limiting, session fixation e estrutura interna exposta via robots.txt

### 📝 Observações
- A sanitização de input aplicada é uma camada de defesa válida, mas não elimina a vulnerabilidade de SQL Injection subjacente. Prepared Statements são necessários para uma correção definitiva.
- O login de clientes está **não funcional** nesta versão como consequência da correção parcial aplicada.

---

## [v0.1] — Baseline Vulnerável Inicial
**Commit:** *(preencher com o hash do commit)*

### 📋 Estado Inicial
Aplicação original sem nenhuma correção de segurança aplicada. Contém todas as vulnerabilidades identificadas na análise estática inicial, servindo como baseline para o estudo comparativo de segurança.

### ⚠️ Vulnerabilidades Presentes
- 4 vulnerabilidades críticas de Injection
- 3 vulnerabilidades de alto risco
- 2 vulnerabilidades de médio risco
- Múltiplos problemas estruturais de segurança

Para detalhes técnicos completos de cada vulnerabilidade, consulte [`SECURITY_REPORT.md`](./SECURITY_REPORT_pt.md).

---

*Para análise técnica detalhada — causas raiz, vetores de ataque e correções — consulte [`SECURITY_REPORT.md`](./SECURITY_REPORT_pt.md).*
