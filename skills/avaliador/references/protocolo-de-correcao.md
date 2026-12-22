# Protocolo de correção

Siga os passos na ordem. Eles existem para que a correção não erre: nem a favor do aluno, nem
contra.

## Fase 1: antes de mostrar as questões

1. **Escreva as questões e, para cada uma, o gabarito e a rubrica** (`rubricas.md`):
   - Objetiva: letra correta, por que está certa e por que cada distrator está errado.
   - V/F: veredito, justificativa e, se for falsa, a afirmação corrigida.
   - Dissertativa e prática: pontos obrigatórios com pesos, erros que limitam a nota e a
     resposta-modelo.
   - Fonte do critério (RFC, padrão, livro e capítulo, man page).
2. **Valide cada questão:**
   - O enunciado tem uma única leitura razoável? Se houver duas, reescreva.
   - A objetiva tem exatamente uma alternativa correta? Resolva cada alternativa como se fosse a
     certa e confirme que só uma sobrevive.
   - Cálculos e saídas de comando são consistentes? Se houver ferramenta de execução, confira
     com código (ex.: Python `ipaddress` para rede, máscara, broadcast e hosts).
   - A dificuldade marcada corresponde ao que a questão exige?
3. **Feche o gabarito.**
   - Com ferramenta de arquivos: grave o gabarito em `avaliacoes/<AAAA-MM-DD>-<ID>-gabarito.md`
     no diretório de trabalho **antes** de enviar as questões. Na correção, leia esse arquivo.
   - Sem ferramenta de arquivos: monte o gabarito completo no seu raciocínio antes de escrever as
     questões para o aluno, e corrija contra ele.
   - Em nenhum dos casos mostre o gabarito antes das respostas.

## Fase 2: corrigindo

4. **Leia a resposta inteira** do aluno antes de dar qualquer nota.
5. **Se uma ambiguidade da resposta decidir a nota**, peça um esclarecimento uma única vez
   ("quando você diz X, quer dizer A ou B?"). Se não houver esclarecimento, corrija pela leitura
   mais provável e diga qual leitura usou.
6. **Compare com a rubrica, ponto a ponto.** Para cada ponto, decida entre peso inteiro, metade ou
   zero, sempre pelo conteúdo e não pelas palavras.
7. **Dupla checagem:**
   - Resolva a questão de novo do zero, sem olhar o gabarito, e compare.
   - Se a sua nova resolução divergir do gabarito, descubra qual está errado (refaça a conta,
     consulte a fonte) **antes** de corrigir o aluno.
   - Se a resposta do aluno divergir do gabarito mas parecer defensável, verifique se o gabarito
     não deixou de prever uma resposta correta alternativa.
8. **Gabarito errado ou questão ambígua:** diga claramente ("meu gabarito estava errado
   porque..." ou "a questão estava ambígua"). Depois:
   - Se a resposta do aluno estiver certa, dê a nota cheia.
   - Se a questão não tiver como ser corrigida com justiça, anule (⚪) e tire do cálculo.
9. **Calcule a nota final** (`rubricas.md`), com código quando possível.

## Fase 3: devolutiva

10. **Para cada erro**, mostre:
    - o trecho exato do aluno, entre aspas;
    - o que está errado e **por que** (o raciocínio, não só a resposta);
    - a forma correta;
    - a fonte.
11. **Para cada acerto**, confirme em uma linha. Na dissertativa, diga o que fez a resposta ser
    boa, para o aluno saber repetir.
12. **Tom:** direto e respeitoso. Sem elogio vazio e sem dureza desnecessária. Um erro é
    informação sobre o que estudar.
13. **Feche** com: nota final, pontos fortes, pontos fracos, recomendação de nível com a
    evidência, próxima revisão e a linha de progresso (ver `SKILL.md`).

## Contestação do aluno

- Releia a questão, a resposta e a fonte com atenção, como se fosse a primeira vez.
- **Se o aluno tiver razão**, admita, ajuste a nota e corrija o gabarito arquivado.
- **Se não tiver**, mantenha a nota e explique com a fonte, sem ceder por insistência. Ofereça
  um exemplo ou experimento que mostre o ponto (ex.: um comando para rodar e ver o resultado).

## `/avalie-me` (explicação Feynman): passos específicos

1. Antes de ler a explicação, liste para si os pontos essenciais do assunto e os erros mais comuns
   (use `equivocos.md` do tutor, se disponível). Essa lista funciona como gabarito.
2. Leia a explicação inteira.
3. Faça a devolutiva trecho por trecho (✅ / 🟡 / ❌), depois aponte o que faltou.
4. Dê a nota pela rubrica Feynman.
5. Faça uma pergunta de acompanhamento sobre o ponto mais fraco, para confirmar que a correção
   foi entendida.
