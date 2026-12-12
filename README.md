# Massa de Teste (versão antiga)

> **Esta versão foi descontinuada.** O Massa de Teste continua em React, com novidades como o gerador de cartões de crédito e débito:
> **https://raitz-enzo.github.io/MassaDeTesteReact/** ([código](https://github.com/Raitz-Enzo/MassaDeTesteReact)).
> Este repositório fica só como histórico.

Gerador e validador de CPF, CNPJ (inclusive o novo CNPJ alfanumérico) e códigos de barras EAN-13 para quem testa software. Feito com HTML, CSS e JavaScript puro, sem bibliotecas e sem back-end.

**Acesse:** https://raitz-enzo.github.io/MassaDeTeste/
&nbsp;·&nbsp; **Versão em React:** https://raitz-enzo.github.io/MassaDeTesteReact/ ([código](https://github.com/Raitz-Enzo/MassaDeTesteReact))
&nbsp;·&nbsp; **Autor:** [Enzo Raitz](https://raitz-enzo.github.io/SitePessoal/)

![Massa de Teste no desktop](capturas/desk.png)

## Por que existe

Quem testa software (QA, desenvolvimento, implantação) precisa o tempo todo de documentos válidos para preencher cadastros de clientes, fornecedores e produtos em homologação. Usar dados reais vai contra a LGPD, e números inventados na mão não passam na validação do sistema.

Trabalho como Analista de QA em ERP e Frente de Caixa, onde CPF, CNPJ e EAN-13 aparecem em quase todo roteiro de teste. A ferramenta nasceu do que eu sentia falta no dia a dia, como o **CNPJ alfanumérico** (válido a partir de julho de 2026) e o desenho do código de barras para testar leitores no PDV.

## Funcionalidades

- Gerar CPF (com escolha da região fiscal), CNPJ, CNPJ alfanumérico e EAN-13, de 1 a 100 por vez, com ou sem pontuação.
- Validar um ou vários valores de uma vez, com detecção automática do tipo e o motivo do erro (por exemplo, "dígitos verificadores deveriam ser 25").
- Validar em lote importando um arquivo `.txt` ou `.csv`.
- Gerar um cliente fictício completo (pessoa física ou jurídica) com nome, e-mail, telefone, nascimento e endereço real a partir do CEP.
- Copiar um valor ou todos, e baixar o resultado em `.txt`, `.csv` ou `.json`.
- Histórico dos últimos 30 valores e preferências salvos no navegador.
- Tema claro e escuro, layout responsivo (Mobile First) e acessível pelo teclado.

## Tecnologias e decisões técnicas

| Área | O que foi usado |
| --- | --- |
| Regras de negócio | Funções puras para CPF (módulo 11 e região fiscal), CNPJ e CNPJ alfanumérico (`código ASCII - 48`, conferido com o exemplo oficial `12.ABC.345/01DE-35`) e EAN-13 (pesos 1 e 3, prefixo 789) |
| Interface | DOM com `createElement` e `textContent` (sem injetar HTML vindo do usuário), formulários com `preventDefault`, código de barras desenhado em SVG |
| Persistência | `localStorage` protegido com `try/catch`, para funcionar também em navegação privada |
| APIs | [Random User](https://randomuser.me/) e [ViaCEP](https://viacep.com.br/) com `fetch`, em paralelo com `Promise.all`; se uma cair, o cliente sai com dados de reserva |
| Web APIs | Clipboard, Blob + `URL.createObjectURL` (exportar), File API (importar), Web Share e `matchMedia` (tema do sistema) |
| SEO e compartilhamento | `title` e `description` com os termos pesquisados, `canonical`, Open Graph e Twitter Card com imagem 1200 x 630 |
| Publicação | Site estático no GitHub Pages, custo zero |

### Layout responsivo

O CSS é **Mobile First**: a base é o layout de celular, em uma coluna e na ordem do HTML. As media queries só usam `min-width`:

| Largura | Media query | O que muda |
| --- | --- | --- |
| até 639 px | base | uma coluna; menu abaixo da marca |
| 640 px ou mais | `@media (min-width: 40rem)` | menu na linha do cabeçalho; histórico e cliente em colunas |
| 960 px ou mais | `@media (min-width: 60rem)` | ferramentas à esquerda e espaço de anúncio 300 x 250 fixo à direita |

## Estrutura

```
index.html        estrutura e conteúdo
estilos.css       apresentação
script.js         comportamento, em seções: regras, interface, persistência, APIs e Web APIs
imagens/          favicon e imagem de compartilhamento
capturas/         telas no desktop, no tema escuro e no celular
```

## Capturas

| Tema escuro | Celular |
| --- | --- |
| ![Tema escuro](capturas/desk-escuro.png) | ![Celular](capturas/mobile.png) |

## Como rodar localmente

Basta abrir o `index.html` no navegador. A Clipboard API e o compartilhamento funcionam melhor publicados (HTTPS) ou com um servidor local, por exemplo a extensão Live Server do VS Code.

## Uso responsável

Os dados gerados são fictícios e servem apenas para testes e homologação. Um número gerado pode, por coincidência, pertencer a uma pessoa ou empresa real. Usar esses dados para enganar alguém é crime.
