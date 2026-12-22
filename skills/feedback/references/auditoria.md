# Auditoria (`/auditar`)

Transforma o histórico de feedback em mudanças concretas nas skills.

## 1. Fontes

Leia da planilha do aluno:

- aba **Feedback** inteira (com foco em Status = Pendente);
- aba **Sessões**: coluna Satisfação (1–5), com data e comando;
- **Regras pessoais** do Perfil (regras que muitos alunos criam podem virar padrão);
- aba **Indicadores**: aderência ao plano, ritmo e revisões vencidas (sinais de que o plano está
  irreal ou de que algo desmotiva).

Se o usuário trouxer feedback de outros alunos (ex.: colado no chat ou de outra planilha
compartilhada), inclua e indique a origem.

## 2. Análise

1. **Satisfação:** média geral, média por comando e tendência nas últimas 4 semanas.
2. **Agrupe** os pontos parecidos em temas (ex.: "explicação longa", "construção exige equipamento
   que o aluno não tem", "questão ambígua", "plano apertado").
3. Para cada tema: quantas vezes apareceu, em que comandos e assuntos, gravidade e exemplos.
4. **Critério de prioridade:**
   - Alta: erro de conteúdo, correção injusta, construção impossível ou insegura, perda de
     registro. Uma ocorrência já basta.
   - Média: algo que se repete (2 ou mais vezes) e atrapalha o estudo.
   - Baixa: preferência de um aluno só. Normalmente vira regra pessoal, não mudança na skill.
5. Separe o que é **regra pessoal** (vale para um aluno) do que é **mudança no ecossistema** (vale
   para todos).
6. Confira também o que funciona bem: não proponha mudar o que os elogios sustentam.

## 3. Relatório

```
## Auditoria — <data>

**Satisfação:** <média> (últimas 4 semanas: <tendência>) · <n> feedbacks, <n> pendentes

### O que está funcionando
- ...

### Problemas encontrados (por prioridade)
1. [Alta] <tema> — <n> ocorrências (<assuntos/comandos>)
   Evidência: "<trecho do feedback>"
   Causa provável: <onde nas skills isso nasce>

### Mudanças propostas
1. <skill>/<arquivo> — <seção>
   Hoje: <trecho atual, curto>
   Proposta: <texto novo>
   Resolve: <itens do feedback>
```

Regras:

- Toda proposta aponta **arquivo, seção e texto exato**. Nada de "melhorar a didática" sem dizer
  como.
- Mudanças pequenas e testáveis. Prefira ajustar uma regra a reescrever um arquivo.
- Não proponha mudanças que reduzam a qualidade do ensino (ver `SKILL.md` §3).
- Se uma mudança afetar o formato da planilha, diga o que muda nas abas e como migrar os dados.

## 4. Aplicação

Depois que o usuário escolher quais mudanças aprovar:

- **Com acesso ao repositório do projeto** (ex.: GitHub conectado nesta sessão): edite os
  arquivos, gere de novo os pacotes `.skill` em `dist/` e faça commit com uma mensagem que cite os
  temas resolvidos. Envio para o repositório só com o ok do usuário.
- **Sem acesso:** entregue os arquivos alterados (ou os `.skill` novos) para o usuário baixar e
  instalar, e o texto das mudanças para ele aplicar no repositório.
- Atualize a aba Feedback: Status = Implementado nos itens resolvidos, com a ação tomada e a data.
  Itens recusados: Status = Descartado, com o motivo.
- Diga ao usuário para reinstalar as skills atualizadas, se for o caso.
