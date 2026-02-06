# context4claude

Setup de comandos e agents para organizar projetos com Claude Code.

## Instalação

Clone na pasta do seu projeto ou copie os arquivos `.claude/` e `CLAUDE.md`.

## Comandos

| Comando | O que faz | Quando usar |
|---------|-----------|-------------|
| `/proj-iniciar` | Baixa repos de exemplo e monta contexto inicial | Projeto novo, do zero |
| `/projeto-iniciado` | Gera contexto de projeto existente | Já tem código, quer organizar |
| `/proj-status` | Mostra estado atual | Ver onde parou |
| `/plan [tarefa]` | Cria plano estruturado em `plans/PLAN-N.md` | Antes de codar qualquer feature |
| `/exec` | Executa o plano com Sonnet | Rodar o que foi planejado |
| `/exec-pro` | Executa com Opus | Quando `/exec` travou em algo difícil |

## Fluxo básico

```
/plan "adicionar autenticação JWT"
/exec
# se travar:
/exec-pro
```

## Personalizando

**Adicionar comando:** crie arquivo em `.claude/commands/nome.md` com prompt do comando.

**Adicionar agent:** crie arquivo em `.claude/agents/nome.md` definindo modelo e ferramentas.

**Mudar comportamento global:** edite as regras em `CLAUDE.md`.

## Estrutura

```
.claude/
  commands/   # seus comandos /slash
  agents/     # agents especializados
plans/        # planos gerados
CLAUDE.md     # instruções globais
```
