---
description: Gera contexto para projeto existente sem CLAUDE.md preenchido
---

Use o agent `context-builder` para:

1. **Explorar estrutura:**
   ```bash
   find . -type f -name "*.ts" -o -name "*.py" | head -30
   ls -la src/ app/ lib/ 2>/dev/null
   ```

2. **Identificar entry points:**
   ```bash
   cat package.json 2>/dev/null || cat setup.py 2>/dev/null
   grep -rn "main\|entry" --include="*.ts" --include="*.py" . | head -10
   ```

3. **Mapear arquitetura:**
   ```bash
   grep -rn "class\|interface\|def " --include="*.ts" --include="*.py" . | head -20
   ```

4. Compilar informações:
   - Arquitetura geral
   - Pastas principais e responsabilidades
   - Fluxo de dados
   - Tecnologias e dependências

5. Atualizar CLAUDE.md seção "Contexto Gerado"

6. Atualizar Status para: `iniciado`
