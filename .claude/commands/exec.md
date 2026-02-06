---
description: Executa o plano atualizando progresso no próprio arquivo
---

Use o agent `plan-executor` para executar o último PLAN-{N}.md.

## Regras

1. **Um checkpoint por vez**
2. **Testar antes de marcar [x]**
3. **Se falhar 2x** → registrar em "Observações" e continuar
4. **Atualizar PLAN-{N}.md** com progresso

## O que NÃO fazer

- ❌ Criar arquivos de relatório
- ❌ Escrever resumos
- ❌ Parar no primeiro erro

## Após execução

Se houver checkpoints bloqueados, use `/exec-pro` para resolver.
