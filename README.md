# SRADV - Site Institucional

## Status
Versao pronta para publicacao estatica, com estrutura institucional completa, responsividade refinada para mobile e paginas internas por area de atuacao.

## Entregue
- Home institucional com hero, escritorio, areas, destaque trabalhista, presenca local, fluxo de atendimento, FAQ e CTA final
- Paginas internas para:
  - Direito Civil
  - Direito Empresarial
  - Direito Criminal
  - Familia e Sucessoes
  - Consultoria Juridica
  - Direito Trabalhista
- Navegacao mobile com menu dedicado, CTA no celular e comportamento responsivo
- Ajustes visuais para mobile, incluindo refinamento das imagens principais
- Efeitos sutis de movimento e microinteracoes
- SEO tecnico basico:
  - `robots.txt`
  - `sitemap.xml`
  - canonical
  - Open Graph
  - Twitter Cards
  - JSON-LD
- Contato institucional por WhatsApp, e-mail e Instagram

## Estrutura do projeto
- `index.html`: pagina principal
- `styles.css`: estilos globais e responsividade
- `script.js`: menu mobile, comportamento do header e animacoes leves
- `areas/`: paginas internas por area de atuacao
- `assets/`: imagens e identidade visual
- `robots.txt`: orientacao para rastreamento
- `sitemap.xml`: mapa de URLs do site

## Canais do escritorio
- WhatsApp: `(91) 98209-6180`
- E-mail: `advsergiorodrigues@gmail.com`
- Instagram: `@adv.sergiorodrigues`
- Atendimento presencial em Belem/PA
- Atendimento online para todo o Brasil
- Consultas com hora marcada

## Publicacao atual
- Base publica configurada para: `https://linksites.github.io/sradv/`
- Projeto pensado para hospedagem estatica

## Revisão do conteúdo jurídico

As três páginas com orientação jurídica detalhada tiveram as fontes consultadas em 25/12/2026. As frequências abaixo orientam a revisão manual pelo escritório.

| Conteúdo | Fontes de referência | Quando conferir |
| --- | --- | --- |
| [Direito Trabalhista](areas/direito-trabalhista.html#legislacao) | [CLT compilada](https://www.planalto.gov.br/ccivil_03/decreto-lei/del5452compilado.htm), [jurisprudência do STF](https://portal.stf.jus.br/jurisprudenciaRepercussao/verandamentoprocesso.asp?classeprocesso=are&incidente=7138684&numeroprocesso=1532603&numerotema=1389) e [Tema 23 do TST](https://juslaboris.tst.jus.br/handle/20.500.12178/243362) | Mensalmente para o Tema 1.389 enquanto o julgamento estiver pendente. Trimestralmente para os demais tópicos e sempre que houver alteração normativa ou decisão relevante. |
| Licença-paternidade | [Lei nº 15.371/2026](https://www2.camara.leg.br/legin/fed/lei/2026/lei-15371-31-marco-2026-798908-publicacaooriginal-178711-pl.html) | Na virada para 2027 e 2028. Antes de divulgar a etapa prevista para 2029, confirmar a condição fiscal do art. 11. Conferir instruções operacionais quando publicadas. |
| Seguro-defeso no [Previdenciário](areas/direito-previdenciario.html) e no [Guia](areas/guia-beneficios.html) | [Lei nº 15.399/2026](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2026/lei/l15399.htm), [atos do Codefat de 2026](https://portalfat.trabalho.gov.br/resolucoes-2/resolucoes-por-ano/2026-2/) e [canais oficiais](https://www.gov.br/pt-br/servicos/solicitar-seguro-defeso-pescador-artesanal) | Antes de cada período divulgado e quando mudarem município, espécie, prazos, documentos ou canais. Consultar também os atos do ano em curso no portal do Codefat. |
| Salário-maternidade e aposentadorias nas duas páginas previdenciárias | [Salário-maternidade no INSS](https://www.gov.br/inss/pt-br/direitos-e-deveres/salario-maternidade/salario-maternidade), [normas do INSS](https://portalin.inss.gov.br/portaria991/2) e [modalidades de aposentadoria](https://www.gov.br/inss/pt-br/direitos-e-deveres/aposentadorias) | Trimestralmente e após decisões ou mudanças nos serviços. Conferir as regras de transição na virada do ano. |

1. Conferir o ato oficial, os artigos aplicáveis, a vigência, as exceções e o público afetado. Para decisões judiciais, verificar o andamento, a tese e eventual suspensão.
2. Atualizar os trechos afetados nas páginas. Quando um tema aparecer em duas páginas, revisar ambas na mesma alteração.
3. Abrir os links citados, confirmar o canal oficial e atualizar a data em `<time>` após a conferência editorial. Atualizar o `lastmod` do sitemap se houver mudança de conteúdo.
4. Registrar no commit os temas revisados e as fontes que motivaram as mudanças.

## Roadmap
### Proxima fase
1. Publicar a versao final em hospedagem/ambiente definitivo
2. Converter imagens principais para formatos mais leves, como WebP/AVIF
3. Adicionar analytics e Search Console
4. Revisar SEO local com foco em Belem/PA e termos juridicos prioritarios
5. Criar formulario real com backend ou integracao externa

### Evolucao futura
1. Criar landing pages mais especificas por tipo de demanda
2. Estruturar blog juridico ou area de conteudo
3. Integrar automacao de captacao e CRM
4. Migrar para React/Next.js, se houver necessidade de expansao
