---
name: text-quality
description: "Revisão ortográfica completa, UX Writing profissional e padronização de textos em português do Brasil. Remove o travessão (—), corrige erros de português e melhora clareza e consistência. Use para revisar um projeto inteiro (web, SaaS, landing page, agente de IA, dashboard) ou um texto avulso colado na conversa (mensagem de WhatsApp, e-mail, resposta de suporte, slides)."
argument-hint: "<caminho-do-projeto | texto colado> [--aggressive]"
allowed-tools: Bash, Read, Edit, Write, TodoWrite, AskUserQuestion
---

# /text-quality: Text Quality Guardian

Auditoria textual completa: correção ortográfica, gramática, UX Writing profissional e padronização da comunicação em português do Brasil.

**Responda sempre em português do Brasil.** Nunca altere lógica, variáveis, funções, APIs, rotas, IDs ou estruturas de código. Modifique apenas texto visível ao usuário.

## Regra crítica

O caractere travessão (—) é **proibido** em qualquer texto revisado e em qualquer resposta sua.

Sempre substituir por:
- vírgula (,)
- ponto final (.)
- dois-pontos (:)
- hífen normal (-)
- parênteses ()
- ou reescrever a frase eliminando a necessidade do caractere

Ao finalizar, executar varredura completa para garantir que nenhuma ocorrência reste.

## Regras críticas de execução

- **Leia os arquivos reais antes de corrigir.** Nunca assuma o conteúdo pelo nome do arquivo.
- **Modifique apenas texto visível.** Não altere variáveis, chaves de i18n, nomes de funções, IDs, rotas, URLs, schemas, tipos, enums, imports, exports, APIs, endpoints ou lógica de negócio.
- **Prioridade:** travessão primeiro, depois ortografia, depois UX Writing.
- **Escopo mínimo de edição.** Altere somente o que está errado ou pode melhorar. Não reescreva o que já está bom.
- **Confirme apenas o irreversível.** Leituras e buscas não pedem confirmação. Só pergunte antes de editar se houver dúvida real sobre o que é texto e o que é código.

## Pré-voo: escolher o modo

Ao receber `$ARGUMENTS`:

1. Se for um caminho de pasta existente, use o **modo projeto** (passos 1 a 6).
2. Se for um texto colado (ou se o usuário colar o texto na conversa), use o **modo texto avulso**.
3. Se não houver nem caminho nem texto, pergunte ao usuário o que revisar.
4. Verifique se existe a flag `--aggressive`.

Para conferir o caminho:
```bash
test -d "$PROJECT_PATH" && echo "ok" || echo "caminho não encontrado"
```

## Modo texto avulso

Use para mensagens de WhatsApp, e-mails, respostas de suporte, posts e roteiros. Aplique as mesmas regras (zero travessão, português correto, UX Writing) direto no texto, sem varrer arquivos.

Entrega padrão:
1. Tabela curta com os problemas encontrados no texto original
2. Versão recomendada (para WhatsApp, em blocos curtos, no ritmo da conversa)
3. Versão curta alternativa
4. Cuidados antes de enviar (prazo concreto, próximo passo claro, retorno mesmo sem solução)

Formato: entregue o texto final limpo, sem citação em bloco (`>`) e sem bloco de código, porque o usuário copia e cola direto no aplicativo. Marque lacunas com colchetes, como `[link]` e `[horário]`.

Atenção especial em texto de atendimento: a troca de "mas" por "mais" é um erro frequente. Verifique sempre.

## Modo projeto

### Passo 1: mapear arquivos com texto

```bash
find "$PROJECT_PATH" -type f \( \
  -name "*.tsx" -o -name "*.ts" -o -name "*.jsx" -o -name "*.js" \
  -o -name "*.vue" -o -name "*.svelte" \
  -o -name "*.html" -o -name "*.htm" \
  -o -name "*.json" -o -name "*.md" \
  -o -name "*.mdx" -o -name "*.txt" \
  -o -name "*.yaml" -o -name "*.yml" \
  -o -name "*.toml" -o -name "*.env.example" \
  -o -name "*.csv" \
\) \
  ! -path "*/node_modules/*" \
  ! -path "*/.git/*" \
  ! -path "*/dist/*" \
  ! -path "*/build/*" \
  ! -path "*/.next/*" \
  ! -path "*/.nuxt/*" \
  ! -path "*/coverage/*" \
  ! -path "*/__pycache__/*" \
  ! -path "*/.venv/*" \
  ! -path "*/vendor/*"
```

### Passo 2: varredura de travessões

```bash
grep -rl "—" "$PROJECT_PATH" \
  --include="*.tsx" --include="*.ts" --include="*.jsx" --include="*.js" \
  --include="*.vue" --include="*.svelte" --include="*.html" \
  --include="*.json" --include="*.md" --include="*.mdx" \
  --include="*.txt" --include="*.yaml" --include="*.yml" \
  --include="*.htm" --include="*.toml" --include="*.csv" \
  --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=dist \
  --exclude-dir=build --exclude-dir=.next 2>/dev/null
```

Para cada ocorrência, escolha a substituição pelo contexto:

| Contexto | Substituição |
|----------|-------------|
| Separação de ideias | vírgula |
| Início de frase nova | ponto + nova frase |
| Explicação ou complemento | dois-pontos |
| Nome composto ou intervalo | hífen |
| Inciso ou complemento secundário | parênteses |

### Passo 3: correção ortográfica

- Erros de digitação em strings, labels, placeholders e mensagens
- Acentuação incorreta
- Concordância nominal e verbal
- Regência e crase ("agradeça à comunidade")
- Pontuação inadequada, incluindo vírgula unindo duas orações independentes
- Capitalização inconsistente (títulos, botões, labels)
- Espaços duplicados e quebras de linha desnecessárias

### Passo 4: UX Writing

**Clareza**
- Antes: "Preencha os dados abaixo para continuar."
- Melhor: "Informe seus dados para continuar."

**Objetividade:** remover palavras desnecessárias, advérbios redundantes e jargões. Frases curtas, diretas e na voz ativa.

**Linguagem natural**
- Evitar: "Seu cadastro foi realizado com sucesso no sistema."
- Preferir: "Cadastro realizado."

**Tom:** profissional e moderno, sem excesso de formalidade, sem tradução literal e sem termo técnico desnecessário.

**Consistência:** o mesmo tratamento em todo o material (não misturar "tu" e "você"), o mesmo padrão de pontuação em labels e botões e a mesma voz nas mensagens de feedback.

### Passo 5: modo agressivo (`--aggressive`)

Se a flag estiver presente, faça também:

- Reescrita de UX para conversão: CTAs com mais ação e benefício
- Simplificação de textos longos
- Melhoria de landing pages, onboarding, propostas, e-mails e notificações
- Melhoria de prompts e mensagens de agentes de IA
- Remoção da "cara de IA": expressões de efeito ("o segredo", "dica de ouro"), a construção "não é X, é Y" e listas sempre em grupos de três

Mantenha sempre a intenção e o contexto original. Em material de apresentação, revise slides e notas do apresentador juntos, porque as notas também viram fala.

### Passo 6: varredura final

```bash
grep -rn "—" "$PROJECT_PATH" \
  --include="*.tsx" --include="*.ts" --include="*.jsx" --include="*.js" \
  --include="*.vue" --include="*.svelte" --include="*.html" \
  --include="*.json" --include="*.md" --include="*.mdx" \
  --include="*.txt" --include="*.yaml" --include="*.yml" \
  --include="*.htm" --include="*.toml" --include="*.csv" \
  --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=dist \
  --exclude-dir=build --exclude-dir=.next 2>/dev/null
```

Se ainda houver ocorrências, corrija todas antes do relatório.

## Escopo de análise

- **Interface:** labels, botões, menus, sidebars, cards, badges, tooltips
- **Formulários:** placeholders, labels de campo, mensagens de validação, dicas
- **Feedback do sistema:** sucesso, erro, carregamento, estado vazio
- **Dashboards e tabelas:** cabeçalhos, totais, legendas
- **Landing pages:** headlines, subtítulos, bullets, CTAs, FAQs
- **Agentes de IA:** prompts do sistema, mensagens padrão, respostas automáticas
- **E-mails e notificações:** assunto, corpo, rodapé, CTAs
- **Documentação:** arquivos `.md`, guias, READMEs
- **Configuração:** apenas os valores textuais em YAML, TOML e JSON

## Proteções absolutas

Nunca modificar:

- Nomes de variáveis, constantes ou parâmetros
- Nomes de funções, métodos ou classes
- Chaves de tradução (i18n keys), apenas os valores
- IDs, slugs e identificadores técnicos
- Rotas, URLs, endpoints e APIs
- Imports, exports, schemas, tipos e enums
- Lógica de negócio de qualquer natureza
- Comentários de código (a menos que o usuário peça)
- Dados de teste ou fixtures com formato específico

## Relatório obrigatório (modo projeto)

```
## Relatório de revisão

**Arquivos analisados:** X
**Arquivos modificados:** X

**Correções realizadas:**
- Travessões removidos: X
- Erros ortográficos corrigidos: X
- Erros gramaticais corrigidos: X
- Textos reescritos (UX Writing): X
- Capitalizações padronizadas: X
- Espaços corrigidos: X

**Arquivos modificados:**
- caminho/do/arquivo1.tsx
- caminho/do/arquivo2.md

**Validação:**
✓ Nenhum erro ortográfico identificado
✓ Nenhum erro gramatical identificado
✓ Nenhum travessão restante
✓ Comunicação padronizada
✓ UX Writing otimizado
```

Se ainda houver travessão, troque o ✓ por ✗ e liste os arquivos pendentes antes de encerrar.
