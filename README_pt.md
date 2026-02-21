# WDSAPP — Estudo de Segurança em Aplicações Web

> Projeto de pesquisa de segurança com análise, documentação e correção progressiva de vulnerabilidades reais em uma aplicação PHP.  
> Cada commit representa uma nova rodada de correções — consulte o [CHANGELOG](./CHANGELOG_pt.md) para o histórico completo de versões.

---

## Sobre

O **WDSAPP** é uma aplicação PHP + MySQL utilizada como base para um estudo prático de **Segurança em Aplicações Web**. O objetivo é identificar, documentar e corrigir vulnerabilidades reais, partindo de uma versão intencionalmente vulnerável e progressivamente tornando a aplicação mais segura.

As vulnerabilidades cobrem categorias do **OWASP Top 10**, incluindo:

- Injection (SQL Injection, Command Injection, XXE)
- Execução Remota de Código via Web Shell
- Path Traversal / Local File Inclusion
- Open Redirect
- Exposição de Informações
- Falhas estruturais de segurança (CSRF, Rate Limiting, Session Fixation)

---

## Estrutura do Repositório

Este é um repositório **somente de documentação**. Contém a análise de segurança, o relatório de vulnerabilidades e o histórico de versões do estudo.

```
secure-code-review/
├── README.md            # Visão geral do projeto (este arquivo)
├── CHANGELOG.md         # Histórico de versões e correções aplicadas
└── SECURITY_REPORT.md   # Análise completa das vulnerabilidades com detalhes técnicos
```

> ⚠️ O código-fonte da aplicação está mantido em um **repositório privado**, pois contém código intencionalmente vulnerável. Este repositório foca na documentação e nos resultados do estudo de segurança.

---

## Vulnerabilidades Identificadas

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

Para detalhes técnicos completos de cada vulnerabilidade — incluindo análise de causa raiz, vetores de ataque e correções recomendadas — consulte [`SECURITY_REPORT.md`](./SECURITY_REPORT_pt.md).

---

## Stack Tecnológica

- **Backend:** PHP 7.4+ com PDO (MySQL)
- **Frontend:** AdminLTE + Bootstrap + jQuery
- **E-mail:** PHPMailer
- **Ambiente local:** MAMP (Apache + MySQL)

---

## Metodologia do Estudo

1. **Análise estática de código** — revisão manual de todos os arquivos PHP para identificar padrões vulneráveis
2. **Documentação de vulnerabilidades** — cada finding documentado com severidade, arquivo afetado, vetor de ataque e correção recomendada
3. **Patching comparativo** — correções aplicadas incrementalmente por commit, comparando o comportamento vulnerável vs corrigido
4. **Mapeamento OWASP** — cada vulnerabilidade mapeada para a categoria correspondente do OWASP Top 10

---

*Estudo de Segurança em Aplicações Web — WDSAPP*
