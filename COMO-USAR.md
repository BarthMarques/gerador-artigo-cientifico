# Gerador de Artigo Científico — como usar

Bartolomeu, este é um app só seu: um arquivo único, que abre com dois cliques, sem instalar nada e sem depender de servidor. Ele nasce para dar conta de duas dores recorrentes do seu fluxo de escrita — montar a arquitetura de um artigo novo e atualizar a lista de referências de um texto já pronto — sempre respeitando a regra de ouro do método: nada de referência, dado ou citação inventada.

## Como abrir
Dê dois cliques em `gerador-artigo-cientifico.html` (pasta `apps/`). Ele abre no seu navegador padrão e funciona offline, exceto quando você mesmo pedir uma busca de referência (aí ele consulta Crossref e OpenAlex, bases públicas e gratuitas).

## Os dois modos

**Modo A — gerar esqueleto de artigo novo.** Você informa tema, objetivo (a promessa) e palavras-chave, escolhe a norma (ABNT, APA, Vancouver, IEEE, ISO 690, Chicago ou um periódico específico) e a estrutura (IMRaD, Humanas/Sociais ou Revisão). O app devolve o esqueleto todo formatado — título, resumo, introdução em ITPR, seções, conclusão em PRLDF — com `[DESENVOLVER]` em cada ponto que só você pode preencher. Pensei nele, por exemplo, para os dois capítulos de tese que você tem em andamento: já sai com a lógica do periódico-alvo (ex.: *Journal of Racial and Ethnic Health Disparities*, em APA) pronta.

**Modo B — atualizar referências de um texto pronto.** Cole o texto e a lista de referências, diga o período que você quer (ex.: 2020–2025) e a norma de destino. O app separa o que está dentro e fora do período, e para cada referência fora oferece: buscar uma substituta real nas bases públicas, manter mesmo assim, ou você mesmo colar um DOI para confirmar os dados. Nada entra na lista final sem sua aprovação — e o que não for confirmável fica marcado `[VERIFICAR]`.

## O que dá para confiar de olhos fechados
- Nunca inventa referência, dado ou resultado — o que não é confirmável fica sinalizado.
- Seu trabalho fica salvo automaticamente no navegador (histórico), sobrevive a fechar e abrir de novo.
- Exporta em .txt, .md ou .doc (compatível com Word).

## O que é franqueza dizer
- A reformatação automática de referências extraídas de texto colado é uma aproximação — funciona melhor quando a referência tem DOI (aí ele confirma os dados reais na Crossref). Sem DOI, ele preserva o texto original marcado, e cabe a você revisar.
- A busca de referências novas exige internet; sem conexão, ele avisa e permite trabalhar manualmente.
- Não lê .docx diretamente — é preciso copiar e colar o texto do Word.
- O botão de IA para melhorar a redação das dicas do esqueleto é opcional e exige sua própria chave (fica só no seu navegador); sem chave, o app funciona normalmente no essencial.

Testei o fluxo inteiro — gerar um esqueleto do zero, atualizar referências de um texto colado, trocar de norma, salvar, recarregar e exportar — e não houve erro no console em nenhuma dessas etapas.
