# text-quality-ptbr

Skill para Claude Code que revisa textos em português do Brasil: ortografia, gramática, UX Writing e padronização. Funciona em um projeto inteiro (site, SaaS, landing page, agente de IA, dashboard) ou em um texto avulso colado na conversa (WhatsApp, e-mail, resposta de suporte, slides).

A skill altera apenas texto visível ao usuário. Variáveis, funções, rotas, IDs, chaves de i18n e lógica de negócio nunca são modificados.

## O que ela faz

- Remove o travessão (—) e troca por vírgula, ponto, dois-pontos, hífen, parênteses ou reescrita
- Corrige ortografia, acentuação, concordância, regência e crase
- Melhora clareza e objetividade com UX Writing
- Padroniza tratamento (tu/você), capitalização e pontuação de botões e labels
- No modo `--aggressive`, reescreve CTAs e tira a "cara de IA" do texto
- Entrega um relatório com tudo o que foi alterado

## Instalação

```bash
mkdir -p ~/.claude/skills/text-quality
curl -fsSL https://raw.githubusercontent.com/eusoualessandrolima/text-quality-ptbr/main/skills/text-quality/SKILL.md \
  -o ~/.claude/skills/text-quality/SKILL.md
```

Ou clone o repositório e copie a pasta `skills/text-quality` para `~/.claude/skills/`.

## Uso

```bash
# Revisar um projeto inteiro
/text-quality /caminho/do/projeto

# Reescrita mais agressiva de UX e CTAs
/text-quality /caminho/do/projeto --aggressive

# Revisar um texto avulso
/text-quality "texto colado aqui"
```

No modo texto avulso, a entrega traz uma tabela de problemas, a versão recomendada, uma versão curta e cuidados antes de enviar, em texto limpo pronto para copiar.

## Contribuindo

Sugestões de regras, exemplos de erros comuns e correções são bem-vindos. Abra uma issue ou envie um pull request.

## Licença

MIT
