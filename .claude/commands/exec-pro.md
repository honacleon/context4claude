---
description: Resolve checkpoints bloqueados com Opus (usar com --model opus)
---

Use o agent `plan-executor-pro` para resolver checkpoints bloqueados.

## Quando usar

Após `/exec` deixar checkpoints com "BLOQUEADO" ou observações de falha.

## Como usar

```bash
claude --model opus
```
Então execute este comando.

## O que o Opus fará

1. Ler PLAN-{N}.md
2. Identificar checkpoints bloqueados
3. Analisar observações do Sonnet
4. Investigar profundamente (web search se necessário)
5. Implementar solução
6. Atualizar PLAN-{N}.md
