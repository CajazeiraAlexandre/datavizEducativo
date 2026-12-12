# Narrativa guiada por dados (data storytelling): modelo de entrega

Modelo para a entrega final do trabalho **Narrativa guiada por dados** (Tópicos Especiais I, IFPI, Campus São Raimundo Nonato, 2026.2). A entrega é um repositório público com três peças: a página com a narrativa, o notebook que refaz os números e a metodologia.

## O que tem aqui

```
datavizEducativo/
├── index.html          a página com a narrativa (em branco, para preencher)
├── analise.ipynb       o notebook que refaz os números (em branco, com as seções das etapas)
├── metodologia.md      fontes, checagem, decisões, uso de IA (em branco)
├── dados/              os CSVs dos seus gráficos e, se forem pequenas, as bases
└── exemplo/            um trabalho completo, com as mesmas peças preenchidas
    ├── index.html
    ├── analise.ipynb
    ├── metodologia.md
    └── dados/
```

Os arquivos da raiz são os seus: troque o que está em maiúsculas e os textos de exemplo. A pasta `exemplo/` mostra o mesmo conjunto preenchido, com o tema "o investimento em ciência e a pós-graduação, governo a governo"; o seu trabalho tem outro tema e outra escala, mas a forma é essa. Quando terminar, você pode apagar a pasta `exemplo/` do seu repositório.

## Como começar (escolha um caminho)

**1. Pelo passo a passo da Etapa 5**, criando o seu repositório do zero e copiando a página e a metodologia de lá:
https://cajazeiraalexandre.github.io/ifpi-2026-2/visualizacao-de-dados/etapa-5-trabalho-final.html

**2. Copiando este modelo pelo navegador:** no alto desta página, clique em **Use this template → Create a new repository**, dê um nome (por exemplo, `narrativa-com-dados`) e deixe como **Public**. Se o botão não aparecer, use **Code → Download ZIP**, descompacte e envie os arquivos a um repositório seu em **Add file → Upload files**.

**3. Clonando com o git**, para quem já usa:

```
git clone https://github.com/CajazeiraAlexandre/datavizEducativo.git narrativa-com-dados
```

Depois crie um repositório seu no GitHub e troque o endereço de destino (`git remote set-url origin ENDEREÇO-DO-SEU-REPOSITÓRIO`) antes do primeiro `git push`.

## Como publicar a página

No seu repositório: **Settings → Pages → Deploy from a branch**, ramo `main`, pasta `/ (root)`, e salve. Em um ou dois minutos a página abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`. Publique logo, mesmo com a página quase vazia, e vá atualizando.

## Como preencher

| Arquivo | O que fazer |
|---|---|
| `index.html` | Abra num editor de texto (o Bloco de Notas serve, ou o VS Code). Repita o bloco `<section>` para cada quadro do roteiro. O código de incorporação de cada gráfico do Flourish entra no lugar do comentário marcado; se o gráfico é uma imagem, use a linha `<img>`. |
| `analise.ipynb` | Abra no Colab (**Arquivo → Fazer upload de notebook**, ou pela aba GitHub). As seções seguem as cinco etapas. Antes de entregar: **Ambiente de execução → Reiniciar sessão e executar tudo**. |
| `metodologia.md` | Preencha cada item; quase tudo já está nos registros das Etapas 1, 2 e 3 do seu notebook. |
| `dados/` | Envie os CSVs dos gráficos (os mesmos que você enviou ao Flourish). |

Para ver um trabalho completo, abra `exemplo/index.html` com dois cliques (precisa de internet).

## A entrega está pronta quando

- o repositório é público e tem a página (`index.html`), o notebook e a metodologia;
- a página está no ar, abre no celular e mostra todos os gráficos;
- começa pela pergunta e pelas duas hipóteses;
- tem de 5 a 7 quadros, na ordem do roteiro, com uma virada ou um limite;
- tem de 3 a 5 visualizações, de pelo menos dois tipos, cada uma com título que diz o achado, fonte e data;
- pelo menos um gráfico tem um destaque e uma anotação; as barras começam no zero;
- termina com a conclusão de cada hipótese, o que os dados não permitem concluir e a seção "Dados e método", com as fontes e o uso de IA;
- o notebook roda do começo ao fim e refaz os números da página;
- a metodologia diz as fontes, a checagem e as decisões.

## Sobre o exemplo

A página do exemplo (`exemplo/index.html`) é uma narrativa interativa em cartões, feita com JavaScript e a biblioteca D3: mostra onde um trabalho pode chegar, mas **não é para editar nem para copiar**. A sua página parte do `index.html` da raiz, em HTML simples, com os gráficos do Flourish incorporados ou em imagem. O que vale conferir no exemplo é o conteúdo: o título que diz o achado em cada cartão, a ordem dos quadros, o "Como ler", as fontes com data e, em "Notas e fontes", o método e o uso de IA.

O notebook e a metodologia do exemplo seguem o mesmo formato dos seus: `exemplo/analise.ipynb` refaz os números principais da página, com um rascunho de cada gráfico e a tabela de cada quadro em `exemplo/dados/`. Dados: MCTI, CAPES, CNPq, Portal da Transparência (CGU) e IBGE, nas datas indicadas em `exemplo/metodologia.md`.

Prof. Alexandre Cajazeira · Tópicos Especiais I (IFPI, Campus São Raimundo Nonato) · 2026
