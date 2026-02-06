# Setup do Fluxo de Desenvolvimento

## 1. Pré-requisitos

### Claude Code
```bash
# Verificar instalação
claude --version
```

## 2. Usar o Template

```bash
# Ou copiar pasta .claude
cp -r projeto-template/.claude ./
cp projeto-template/CLAUDE.md ./
mkdir -p plans start
```

## 3. Comandos Disponíveis

| Comando | Quando usar |
|---------|-------------|
| `/proj-status` | Ver estado atual |
| `/proj-iniciar` | Projeto novo com repos de exemplo |
| `/projeto-iniciado` | Projeto existente sem contexto |
| `/plan [demanda]` | Mapear e estruturar execução |
| `/exec` | Executar plano |
| `/exec-pro` | Resolver bloqueios (usar `--model opus`) |

## 4. Fluxo Típico

```bash
# Projeto novo
1. Colocar repos exemplo em ./start/
2. /proj-iniciar
3. /plan "implementar feature X"
4. /exec
5. /exec-pro  # só se houver bloqueios

# Projeto existente
1. /projeto-iniciado
2. /plan "fix bug Y"
3. /exec
4. /exec-pro  # só se houver bloqueios
```

## Estrutura Final

```
seu-projeto/
├── CLAUDE.md
├── .claude/
│   ├── settings.json
│   ├── agents/
│   ├── commands/
│   └── skills/
├── plans/
├── start/           # repos exemplo (opcional)
└── src/
```
