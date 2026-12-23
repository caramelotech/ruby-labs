# AGENTS.md

Orientações especializadas para agentes de IA trabalhando com este repositório de conteúdo.

## Contexto do Projeto

Este é o repositório de **conteúdo** do Ruby Labs (Caramelo Tech):

- **Conteúdo publicado:** só o que está em `notes/`, Markdown puro em português brasileiro, sem frontmatter
- **Publicação:** o repositório hub [labs](https://github.com/caramelotech/labs) busca as notas daqui e publica em `https://caramelotech.com.br/labs/ruby/`
- **Sem build:** não há dependências, testes ou comandos. `examples/` é o lugar para código de apoio, que não vai para o site

Veja o [README.md](README.md) para a visão geral do repositório.

## Seções de conteúdo

Cada pasta em `notes/` é uma seção do site. Use o escopo para decidir onde uma nota nova entra. Esta lista só muda quando uma seção é criada ou muda de escopo.

- **Notas soltas na raiz** (`01-`, `02-`) - introdução à linguagem e Ruby para automação de testes. Cada uma tem uma entrada `slug` em `sidebar.json`
- **`pratica/`** - exercícios (`01-exercicios.md`) e projetos (`02-projetos.md`)

## Tarefas Comuns

### Adicionar uma nova nota

1. **Escolha o local:** a raiz de `notes/` (use o próximo prefixo numérico) ou uma nova subpasta de tema. Nota solta também precisa de `{ "slug": "NN-nome" }` em `sidebar.json`
2. **Nomeie com prefixo numérico** para controlar a ordem na barra lateral
3. **Primeira linha = título:** comece o arquivo com `# Título da Nota` - o site usa esse H1 como título da página
4. **Sem frontmatter:** escreva direto o Markdown

Exemplo de nota nova (`notes/03-gems-essenciais.md`):

```markdown
# Gems Essenciais

## Introdução

Conteúdo aqui...
```

### Criar nova seção de tema

1. Crie a subpasta em `notes/nova-secao/` com ao menos uma nota
2. Adicione a seção em `sidebar.json`:
   ```json
   { "label": "Título da Seção", "directory": "nova-secao" }
   ```

3. Descreva o escopo da nova pasta em "Seções de conteúdo", no `notes/index.md` e na tabela "Conteúdo" do `README.md`

## Regras de Conteúdo

- Use **hífens (-)**, não travessões (—)
- NÃO use `---` para separar seções (apenas para notas/atribuições no final do arquivo)
- Apenas um `# H1` por arquivo, na primeira linha
- Imagens ficam junto das notas e são referenciadas com caminho relativo em sintaxe Markdown: `![descrição](./assets/img.png)` - nunca `<img>` HTML nem caminho absoluto
- Links para outras notas do site: caminho completo `/labs/ruby/<pasta>/<arquivo-sem-.md>/`, com o prefixo numérico (ex: `/labs/ruby/pratica/01-exercicios/`)

## Publicação

- Push em `main` alterando `notes/` ou `sidebar.json` dispara o workflow `notify-hub.yml`, que aciona o rebuild do site no hub
- Para validar como a nota fica no site, clone o hub ao lado deste repositório e rode nele: `npm install && npm run fetch:local && npm run build`

## Git Conventions

- **NUNCA** fazer `git commit` ou `git push` automaticamente
- Apenas executar comandos git quando explicitamente solicitado pelo usuário
- Comunicar claramente o que será commitado antes de executar
