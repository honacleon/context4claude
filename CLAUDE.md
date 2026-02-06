# Contexto do Projeto

**Objetivo:** [preencher após PROJ-INICIAR]
**Stack:** [preencher após PROJ-INICIAR]
**Status:** não iniciado

---

## Estrutura

```
./
├── CLAUDE.md              # Este arquivo
├── .claude/
│   ├── agents/            # Subagents especializados
│   └── commands/          # Comandos /slash
├── plans/                 # Planos gerados (PLAN-N.md)
├── start/                 # Repos exemplo + docs (fase inicial)
└── src/                   # Código do projeto
```

---

## Comandos Disponíveis

| Comando | Descrição |
|---------|-----------|
| `/proj-status` | Estado atual do projeto |
| `/proj-iniciar` | Setup com repos de exemplo |
| `/projeto-iniciado` | Gera contexto de projeto existente |
| `/plan [demanda]` | Mapeia e estrutura plano de execução |
| `/exec` | Executa plano com auto-correção |
| `/exec-pro` | Resolve bloqueios com Opus (`--model opus`) |

---

## Agents Disponíveis

| Agent | Modelo | Uso |
|-------|--------|-----|
| `context-builder` | Haiku | Explorar código, gerar resumos |
| `plan-executor` | Sonnet | Executar planos |
| `plan-executor-pro` | Opus | Resolver problemas complexos |

---

## Fluxo Típico

```
/plan "implementar feature X"   → Haiku mapeia e organiza
/exec                           → Sonnet executa
/exec-pro                       → Opus resolve bloqueios (se houver)
```

---

## Regras Globais

1. **Progresso no PLAN-{N}.md** - não criar arquivos extras
2. **Checkpoints atômicos** - cada um testável isoladamente
3. **Observações de falha** - registrar no próprio plano
4. **Opus só quando necessário** - Sonnet resolve a maioria
5. **Logs obrigatórios** em pontos críticos para auto-correção
6. **Checkpoints atômicos** - cada um testável isoladamente
7. **Sem redundância** - referenciar, não repetir
8. **Rastreabilidade** - PLAN-EXPLO-N → PLAN-EXEC-N
---

## Contexto Gerado
<!-- Preenchido automaticamente -->

### Objetivo Detalhado
[a definir]

### Snippets Chave
[a definir]

### Documentação Crítica
[a definir]

### Entregável Esperado
[a definir]
