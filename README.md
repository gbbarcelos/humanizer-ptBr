# humanizer-ptBr

Skill para o Claude Code que reescreve textos em português do Brasil com cara de IA para que soem como a pessoa que escreveu, sem mudar o que dizem.

É uma adaptação da skill [humanizer](https://github.com/blader/humanizer), feita para o inglês, com exemplos e ressalvas da página [Wikipédia:Sinais de texto gerado por inteligência artificial](https://pt.wikipedia.org/wiki/Wikip%C3%A9dia:Sinais_de_texto_gerado_por_intelig%C3%AAncia_artificial).

**Antes:**
> Vale ressaltar que a nova biblioteca municipal não é apenas um espaço de leitura, mas um verdadeiro polo cultural. Aninhada no coração do centro histórico, ela conta com um acervo rico e diversificado, fomentando o hábito da leitura e consolidando-se como referência para a comunidade.

**Depois:**
> A nova biblioteca municipal fica no centro histórico e tem 40 mil livros. Além do empréstimo, oferece oficinas de escrita aos sábados.

(No exemplo, os números e as oficinas são detalhes que a pessoa precisa fornecer. A skill não inventa fatos: quando falta um dado, ela pergunta ou escreve uma frase mais simples.)

## O que muda em relação à versão em inglês

A Wikipédia em português avisa que os estudos sobre "palavras de IA" foram feitos em inglês e que traduzir a lista não prova que os equivalentes sejam sinais em português. Por isso a skill dá mais peso aos padrões de estrutura, que aparecem em qualquer língua, e trata o vocabulário como indício só quando várias palavras aparecem juntas.

Padrões adaptados ao português:

- gerúndio pendurado no fim da frase ("..., destacando sua importância");
- "serve como", "atua como", "configura-se como" e "conta com" no lugar de "é" e "tem";
- conectivos em série ("Além disso", "Vale ressaltar que", "Dessa forma" abrindo todo parágrafo);
- travessão em excesso, mantendo o travessão de diálogo;
- aberturas como "Vamos lá", "Bora entender" e "Sinceramente?";
- tradução literal do inglês ("endereçar um problema", "aplicar para uma vaga");
- locuções de enchimento ("a fim de", "devido ao fato de que") e clichês de redação ("nos dias de hoje");
- advérbios de ênfase em excesso e gerundismo ("vou estar enviando").

Antes de entregar, a skill também revisa o português da versão final (regência, crase, colocação pronominal) e confere que valores, datas, CPF, números de processo e de dispositivos legais não mudaram.

Situações em que a skill não mexe:

- registro jurídico e de concurso ("Trata-se de ação...", "cabe salientar", "diante do exposto", "outrossim"), além de citações de lei, súmula, OJ, tese e julgado;
- variedades do português (europeu, africano) e problemas de tradução;
- fórmulas de cortesia de e-mail, como "Fico à disposição".

## Instalação

No Claude Code, instale como plugin:

```
/plugin install humanizer-ptbr --marketplace gbbarcelos/humanizer-ptBr
```

Ou clone o repositório dentro da pasta de skills do Claude Code:

```
git clone https://github.com/gbbarcelos/humanizer-ptBr ~/.claude/skills/humanizer-ptbr
```

Ou, se o repositório já estiver em outra pasta, crie um link:

```
ln -s /caminho/para/humanizer-ptbr ~/.claude/skills/humanizer-ptbr
```

## Uso

No Claude Code, digite `/humanizer-ptbr` seguido do texto ou do caminho do arquivo:

```
/humanizer-ptbr revise o arquivo notas/artigo.md
```

Para texto colado, a skill devolve uma primeira reescrita, os sinais que sobraram e a versão final. Para arquivo, ela grava só a versão final e altera apenas a prosa, sem tocar em código, links ou metadados.

## Licença e créditos

MIT. Veja [LICENSE](LICENSE).

- Skill original: [humanizer](https://github.com/blader/humanizer), de Siqi Chen (MIT).
- Exemplos e ressalvas em português: [Wikipédia:Sinais de texto gerado por inteligência artificial](https://pt.wikipedia.org/wiki/Wikip%C3%A9dia:Sinais_de_texto_gerado_por_intelig%C3%AAncia_artificial) (CC BY-SA 4.0).
