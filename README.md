# Periódicos da Área 27 (CAPES 2025–2028)

Sistema web estático para consultar a classificação de periódicos (MB, B, R, F) segundo a Ficha de Avaliação da Área 27 da CAPES (Administração Pública e de Empresas, Ciências Contábeis e Turismo), quadriênio 2025–2028, divulgada em 23/05/2025.

## O que mostra
- Conceito CAPES pela melhor posição entre ABDC, ABS (AJG), JCR, SJR e SPELL, com o ajuste do SciELO Brasil.
- Indicadores por revista: ABDC, SJR (melhor quartil), SPELL (impacto, quartil e faixa) e SciELO.
- **Versão pública:** os dados do JCR (Clarivate) e da ABS (Chartered ABS) não são incluídos, pois os termos de uso não permitem redistribuição. Quem tem acesso pode importá-los na própria página; eles ficam só no navegador e passam a valer na classificação. Sem eles, algumas revistas podem aparecer com conceito abaixo do oficial.
- Indicador **PPGA Afya Unigranrio**: revista apta se tiver B ou MB pela CAPES ou estiver no Q1 do SPELL e no SciELO (leitura mais benéfica).
- Filtros: nacionalidade, área do periódico, base de origem, conceito CAPES e aptidão PPGA.
- Texto literal das regras da ficha que baseiam os conceitos.

## Bases usadas
| Base | Versão |
|---|---|
| ABDC Journal Quality List | 2025 v3 (set/2026) |
| ABS Academic Journal Guide | não incluído (importável) |
| SJR (SCImago) | 2025 |
| JCR (Clarivate) | não incluído (importável) |
| SPELL | Impacto 5 anos sem autocitação |
| SciELO Brasil | coleção atual (30/11/2026) |
| OpenAlex | país e ISSN complementares |

## Como usar
Abra `index.html` por um servidor web (por exemplo, GitHub Pages ou `python3 -m http.server`). A página carrega `journals.json`.

## Scripts
A pasta `scripts/` tem os scripts Python usados para montar `journals.json`. Eles esperam os arquivos originais de cada base (não incluídos neste repositório).
