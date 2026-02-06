---
name: meu-skill
description: Descrição clara de quando usar este skill e o que ele faz
---

# Meu Skill

## O que faz
[Explicação do propósito do skill]

## Quando usar
- Situação 1
- Situação 2

## Instruções
[Instruções detalhadas que o Claude seguirá]

## Exemplos
[Exemplos práticos de uso]


--- 

# COMO CRIAR UM SKILL DE FORMA PRATICA

# No Claude Code, adicione o marketplace oficial
/plugin marketplace add anthropics/skills

# Instale o skill-creator
/plugin install skill-creator@anthropic-agent-skills
```

Depois é só pedir:
```
"Use o skill-creator para criar um skill que [descreva o que você quer]"
```

O skill-creator vai te fazer perguntas interativas e criar o skill completo pra você!

### Opção 2: Criar Manualmente (estrutura 2026)

**Estrutura de pastas:**
```
meu-skill/
├── SKILL.md (obrigatório)
├── scripts/ (opcional - código Python/Bash)
├── references/ (opcional - documentação)
└── assets/ (opcional - templates, imagens)

---