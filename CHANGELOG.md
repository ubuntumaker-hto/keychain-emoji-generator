# Histórico de alterações

## Não publicado — 8.1.0

- Referencia o documento central de monitoramento no README e esclarece a configuração de produção e a pendência da Medição otimizada. Base `ccb17d5`. Alteração em `README.md` e `CHANGELOG.md`.
- Adiciona GA4 com Consent Mode básico, escolha persistente e revogação.
- Configura URL canônica e título próprios para esta ferramenta, com isolamento da preferência e dos cookies.
- Base: `42a6964`. A integração adiciona `analytics.js` e `analytics.css` e atualiza `index.html` e `README.md`.
- Regressão Playwright/Chromium aprovada: seleção da coleção OpenMoji e disponibilização da exportação, com miniaturas da galeria simuladas. Consentimento, revogação e bloqueio de ambientes foram testados com requisições do GA4 simuladas e sem servidor local.
- Prepara a ativação em produção a partir de `cbf5851`. A coleta continua condicionada ao consentimento e às URLs oficiais sem consulta.
- Regressão no Chromium aprovada com coleta simulada e bloqueio nas URLs inelegíveis.
