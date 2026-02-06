---
description: Mapeia e estrutura plano de execução para uma demanda
---

# Entrada
$ARGUMENTS = descrição da demanda (feature, bugfix, refactor)

# Processo

Use o agent `context-builder` para:

## Fase 1: Explorar

1. **Buscar arquivos relacionados:**
   ```bash
   grep -rn "[palavras-chave]" --include="*.ts" --include="*.py" .
   ```

2. **Mapear dependências:**
   ```bash
   grep -rn "import.*[arquivo]" --include="*.ts" .
   ```

3. **Identificar:**
   - Arquivos a modificar
   - Arquivos a criar
   - Funções/classes afetadas

## Fase 2: Organizar

4. **Ordenar por dependência** - o que precisa existir primeiro
5. **Agrupar em checkpoints testáveis**
6. **Definir critério de sucesso** para cada checkpoint

## Output

Verificar qual o ultimo plano criado para seguir a numeração e não sobreescrever plano existente `./plans/PLAN-EXPLO-{N}.md`:

Criar `./plans/PLAN-{N}.md`:

```markdown
# PLAN-{N}: [título da demanda]

## Demanda
$ARGUMENTS

## Checkpoints

### CP-1: [nome descritivo]
**Arquivos:** `arquivo1.ts`
**Tarefas:**
- [ ] Implementar X
- [ ] Implementar Y
**Teste:** [como validar]
**Sucesso:** [critério objetivo]

### CP-2: [nome]
**Depende de:** CP-1
**Arquivos:** `arquivo2.ts`
**Tarefas:**
- [ ] ...
**Teste:** ...
**Sucesso:** ...

## Métricas Globais
- [ ] Build passa
- [ ] Testes passam
```

## Princípios

- Checkpoints atômicos (testáveis isoladamente)
- Máximo 3-5 tarefas por checkpoint
- Critério de sucesso objetivo e verificável
- Sem redundância - ser direto
