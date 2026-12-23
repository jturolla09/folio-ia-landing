# Plano de atualização da landing: novidades do app

Status: rascunho. Nada deste plano vai ao ar antes das features estarem em produção. Cada bloco abaixo só é aplicado em `index.html` depois que o PR correspondente do app (folio-ia) for publicado.

## Regras de copy (valem para tudo)

- Organização, nunca interpretação. Nada de "diagnóstico", "análise", "alerta", "risco", "insight". A palavra "diagnóstico" só aparece em negação (FAQ já existente).
- Sem travessão longo, sem exclamação, sem emoji como ícone (DESIGN.md / PRODUCT.md).
- Vacinas: o app só mostra a próxima dose quando ela está escrita na carteira. A landing nunca promete "calcula a próxima dose" nem "diz quando você deve vacinar".
- Compartilhar com médico: é um link, não uma conta de médico. Não prometer "seguro" absoluto; falar dos controles reais (prazo, PIN opcional, revogar, registro de acessos).
- Imagens: o app guarda, agrupa e deixa ver as séries. Não "lê" a imagem. O laudo continua sendo o do médico.
- Plano pago: decisão do João (21/12): a landing não cita Premium, limites nem preço. Nenhuma frase de plano nos blocos.

## Mapa: feature, onde entra na página, gate de publicação

| PR | Feature | Onde na landing | Publicar quando |
|----|---------|-----------------|-----------------|
| #112 | Filtros por tipo + imagem agrupada por região | Nova seção "Tudo no seu arquivo" (bloco A) + FAQ de arquivos | #112 em produção |
| #109 | Link do visualizador (PACS) no exame | Bloco B (exame de imagem), item "link do visualizador" | #109 + migração aplicada |
| #110 | Importar ZIP/DICOM, séries com miniaturas e visualizador | Bloco B, item "imagens no arquivo" | #110 em produção |
| #114 | Guia de como subir exame de imagem | Bloco B, frase de apoio; FAQ "como subo um exame de imagem" | #114 em produção |
| #113 | Vacinas com próxima dose | Bloco C | #113 + 2 migrações aplicadas |
| #115 | Compartilhar imagens com médico por link | Reescreve beat 3 ("Você leva o histórico...") + FAQ | #115 + migração + funções exam-share-* no ar |

Ordem sugerida de merge na landing segue a ordem de produção do app. Cada bloco é independente, então dá para publicar um por vez.

## Bloco A: filtros e grupos (após #112)

Nova seção paper entre o beat 2 (valores) e o beat 3 (consultório), numerada 02, e o beat 3 vira 03.

- Eyebrow: Seu arquivo inteiro
- H2: Cada tipo de exame no seu lugar.
- Corpo: Sangue, imagem, vacinas e bioimpedância no mesmo arquivo. Filtre por tipo e, nos exames de imagem, veja tudo agrupado por região do corpo, como joelho direito, joelho esquerdo ou pé, sempre em ordem de data.
- Visual: mockup HTML (padrão do `app-frame` atual) com os chips Todos / Sangue / Imagem / Vacinas / Bioimpedância e a lista de Imagem agrupada por região. Referência pronta: `/mnt/project-files/exam-grouping/4-imagem-por-regiao.png` (mockup aprovado, variação B).
- Atualizar `llms.txt`: "Organiza exames por tipo (sangue, imagem, vacinas, bioimpedância) e agrupa exames de imagem por região do corpo."

## Bloco B: exame de imagem completo (após #109, #110, #114)

Seção cobalt (respeita o ritmo cobalt/paper).

- H2: Laudo e imagens no mesmo exame.
- Corpo: Guarde o laudo, as imagens da ressonância ou tomografia e o link do visualizador do laboratório juntos, em um exame só. Cada parte é opcional.
- Três itens curtos:
  - Link do visualizador. Cole o link que o laboratório enviou e abra com um toque.
  - Imagens no arquivo. Envie o ZIP do exame e o Folio AI separa as séries, com miniaturas, para você rolar as fatias.
  - Passo a passo. Um guia dentro do app mostra como pegar o ZIP no portal do laboratório.
- Visual: mockup em HTML com ilustrações, nunca exame real.
- FAQ "Quais arquivos posso enviar?" passa a: PDFs de sangue e bioimpedância têm os valores extraídos. Exames de imagem podem ser guardados com laudo, ZIP de imagens e link do visualizador.
- Novo FAQ: "Como subo um exame de imagem?" Resposta curta apontando o guia do app.

## Bloco C: vacinas (após #113)

- H2: Sua carteira de vacinação, guardada.
- Corpo: Fotografe a carteira. O Folio AI registra cada dose e, quando a carteira traz a data da próxima dose, gera um lembrete no seu calendário. Faltando menos de seis meses, a dose aparece em "Próximas vacinas".
- Nota de rodapé do bloco: A data da próxima dose vem do que está escrito na carteira. O Folio AI não calcula esquemas de vacinação.
- Visual: mockup do card "Próximas vacinas" com dados fictícios.
- Atenção: lembrete é arquivo de calendário (.ics) com alarme, não push. Não escrever "notificação".

## Bloco D: compartilhar com o médico (após #115) e beat 3

Reescrever o beat 3 atual ("Você leva o histórico para o consultório"), mantendo a frase de limite.

- H2 (mantém): Você leva o histórico para o consultório.
- Corpo novo: Gere um link para o exame, escolha por quanto tempo ele vale (7 dias por padrão, ou 24 horas) e, se quiser, proteja com PIN. O médico abre as imagens no navegador, sem criar conta. Você pode cancelar o link quando quiser e ver quando ele foi aberto.
- Mantém a linha: Sem diagnósticos, sem interpretações médicas. Só organização.
- Pendente no produto: aviso por e-mail ao paciente em novo acesso ainda não existe. Não citar na landing.
- Download das imagens vem ligado por padrão e é registrado. Se citar, citar com isso ("o download fica registrado").
- Novo FAQ: "Como funciona o link para o médico?" Cobrir prazo, PIN, cancelamento e registro de acessos. Incluir a ressalva: quem tem o link (e o PIN, se houver) abre o exame, por isso o link expira e pode ser cancelado.
- Privacidade: a Política de Privacidade e `terms-of-service.html` precisam citar o compartilhamento por link e o armazenamento de imagens antes de publicar este bloco. Isso é pré-requisito, não opcional. Rever também `account-deletion.html` (imagens e links são apagados junto com a conta?).

## Hero e SEO (último passo, quando todos estiverem no ar)

- Hero sub: manter. Não inflar. Opcional: "Sangue, imagem e vacinas em um lugar só." como linha secundária.
- `llms.txt` e meta description: acrescentar imagem, vacinas e compartilhamento com médico por link; manter a seção "Limites do produto" intacta.
- `sitemap.xml`: sem mudança (página única).
- Atualizar `hero-app-*.webp` se a home do app mudar com os filtros (SHAPE.md, "Asset Regeneration").

## Verificação antes de cada publicação

1. Rodar o checklist de copy acima (grep por "diagnóstic", "interpret", "alerta", "risco", "—", "!").
2. Conferir no Chrome mobile 320 px e desktop; `prefers-reduced-motion`.
3. Confirmar que nenhum print mostra exame real de pessoa identificável.
4. Merge só depois do deploy do app correspondente. Vercel publica a landing no merge, então o merge é o gate.

## Decisões do João (21/12)

1. Não citar Premium, limites nem preço. Feito neste plano.
2. Compartilhar com médico entra no lugar do beat 3 atual (texto só, sem visual). Não desloca nenhuma seção. Se crescer, o bloco A (filtros) é o que fica menor, como faixa curta.
3. Mockups com ilustrações. A ressonância real não pode ser publicada.

## Avaliação dos prints

- Lista de séries do exame (`prints-reais/`): NÃO usar. O João decidiu (21/12) que a ressonância real não pode aparecer em página pública. Ficam as ilustrações.
- Filtros e grupos por região (`exam-grouping/4-imagem-por-regiao.png`): dados fictícios, ficou bom, serve como está.
- Tela do médico (`exam-sharing/prints/6-medico-series.png`): não serve. Usa elipses cinza de teste no lugar das imagens e metade da tela vazia. Substituída por mockup com ilustrações.
- Guia de upload (`prints-guia/2-guia-aberto.png`): ainda não revisado para landing.
- Todos os prints são capturas em tela estreita (celular). Na landing entram dentro da moldura de celular já usada no hero, convertidos para webp.

## Revisão de design (21/12)

- O bloco do médico virou seção em largura total, com duas telas: o que você vê e o que o médico vê.
- Título trocado para "Seu médico vê as imagens. Sem criar conta.", porque o link compartilha só as imagens de um exame, não o histórico.
- A frase "Sem diagnósticos, sem interpretações médicas" voltou ao tamanho de texto normal.
- Miniaturas são ilustrações, não exames reais. Decisão final do João.
- Os blocos já estão todos em `index.html` neste PR: mesclar publica todos de uma vez. Para publicar por etapas, separar em PRs.
- Política de Privacidade, Termos, exclusão de conta e `llms.txt` já estão neste PR.

## Conferir antes do merge

- Trocar a data "Última atualização" da Política e dos Termos pelo dia da publicação.
- Política e Termos dentro do app (`legal.*` em pt-BR.json e en.json do folio-ia) são textos separados: as mesmas mudanças foram mescladas no folio-ia #120 (22/12/2026).
- Exclusão de exame pela lista e "Apagar todos os exames": corrigido na main do folio-ia (22/12/2026), as imagens saem junto.
- Mesclado não é publicado: confirmar que funções, web e Android estão no ar para o público.
- Nome e nascimento do paciente: desde o commit 8dc1fed do #115, aparecem na tela do médico e saem dos arquivos baixados (remoção no navegador). Os originais continuam guardados e ainda podem ser obtidos por quem tem o link. Se a remoção passar para o servidor, atualizar a Política.
- Laudo no link do médico (folio-ia #130): textos prontos em `/mnt/project-files/landing/laudo-no-link.patch` (Política, Termos, landing, FAQ, llms.txt). Aplicar só quando o #130 estiver no ar; antes disso o link leva só imagens.
