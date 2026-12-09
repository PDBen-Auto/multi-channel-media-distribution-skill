# Distribuição coordenada de conteúdos

<!-- product-guide:20261209:start -->

## Quando escolher este fluxo

### `multi-channel-media-distribution`

Para editores de campanhas: converte um briefing aprovado em rascunhos por canal, filas de revisão e estados de publicação verificáveis.

**Resultado e limites do caso.** Histórico sem dados sensíveis de acessório outdoor: rascunhos de cerca de 18 s e adaptações. Só três canais tinham conta verificada historicamente; não comprova sete publicações. Ações exigem autorização.

[Entrada oficial do Skill](https://github.com/PDBen-Auto/multi-channel-media-distribution-skill/blob/main/SKILL.md) · [Caso em inglês](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/en.html) · [Caso em chinês](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/zh-CN.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

Use o idioma explicitamente solicitado; caso contrário, siga o idioma do pedido. Preserve comandos, identificadores, chaves JSON, valores enumerados, unidades e citações originais. Distinga traduções e originais. Não deduza país, moeda ou jurisdição pelo idioma. Leia as referências detalhadas relevantes e mantenha todas as verificações e autorizações existentes.

## Instalação e utilização

Transfira ou clone o repositório e copie o diretório do Skill indicado, com as suas references, scripts, assets e demais dependências existentes, para o diretório de Skills do ambiente. Preserve o nome e SKILL.md. Mudar o idioma da documentação não exige outra instalação. Os comandos são opções, não provas de instalação ou ativação.

```sh
git clone https://github.com/PDBen-Auto/multi-channel-media-distribution-skill.git
```

## Distribuição coordenada de conteúdos

`multi-channel-media-distribution`

Adaptar uma campanha verificada para Facebook, Reddit, TikTok, YouTube, X, Instagram e LinkedIn segundo a seleção e ordem do utilizador.

Diretório do Skill: `.`

**Fundamento e dependências**

Agente, provas, conteúdos com direitos e escrita local. Python 3.10+ para utilitários; ferramentas multimédia/FFmpeg e regras atuais conforme necessário. Ações online exigem conta verificada, ligação e permissão concreta.

**Entradas**

Brief com público/objetivo/idioma/CTA/ordem, direitos, autorização de edição/submissão por canal, destino/visibilidade/regras e histórico. Por defeito, sem escrita externa.

**Saídas**

Em input/work/output: provas e conteúdos reais partilhados, textos por canal, revisão/passagem, registo de execução e relatório transportável Markdown/HTML autónomo.

[Procedimento · Limites e condições de interrupção · Exemplo de pedido](references/i18n/pt.md)

> Use `$multi-channel-media-distribution` — Preparar sete conjuntos em inglês com factos verificados e deixar a submissão final ao utilizador após preparar os editores em ordem; responda em português e preserve as provas, os dados desconhecidos e os limites de autorização.

## Cobertura linguística e validação

Este guia localizado cobre objetivo, requisitos, entradas, saídas, passos, exemplos e limites; não traduz todas as referências linha por linha. Referências técnicas detalhadas, casos históricos, erros de scripts, interfaces de exemplo e imagens mantêm o idioma original e podem ser explicados a pedido. Verificam-se estrutura, ligações e restrições essenciais; não se afirma revisão por falantes nativos de cada idioma.

Antes da entrega, confira entradas, provas, valores em falta, ficheiros e critérios de conclusão originais. Assinale como não verificados os passos não executados; o sucesso de um script não valida conclusões comerciais.
