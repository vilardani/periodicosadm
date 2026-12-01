# Periódicos da Área 27 (CAPES 2025–2028)

Acesse: https://vilardani.github.io/periodicosadm/

**Autora:** Danielle Vilar · [LinkedIn](https://www.linkedin.com/in/danielle-vilar/) · [Currículo Lattes](https://busca-cv-lattes.cnpq.br/curriculo/6908466899592593)

Sistema web estático para consultar a classificação de periódicos (MB, B, R, F) segundo a Ficha de Avaliação da Área 27 da CAPES (Administração Pública e de Empresas, Ciências Contábeis e Turismo), quadriênio 2025–2028, divulgada em 23/05/2025.

## O que mostra
- Conceito CAPES pela melhor posição entre ABDC, ABS (AJG), JCR, SJR e SPELL, com o ajuste do SciELO Brasil.
- Indicadores por revista: ABDC, ABS (AJG 2024), JCR (quartil JIF), SJR (melhor quartil), SPELL (impacto, quartil e faixa) e SciELO.
- Indicador **PPGA Afya Unigranrio**: revista apta se tiver B ou MB pela CAPES ou estiver no Q1 do SPELL e no SciELO (leitura mais benéfica); revistas nacionais de outras áreas não recebem o selo.
- Escopo: todas as áreas por padrão; o filtro de área permite restringir a Administração e correlatas ou ver "Outras áreas" (Estratégia, Contabilidade, Finanças, Economia, Adm. Pública, Marketing, Turismo, Pessoas, Inovação, Operações e Sistemas de Informação).
- Link para o site oficial de cada revista (OpenAlex/SciELO) e links de consulta ao SJR (SCImago) e ao Portal ISSN.
- Acesso aberto, indexação no DOAJ e taxa de publicação (APC, em US$) quando informada pelo OpenAlex.
- Exportação da lista filtrada para Excel ou CSV.
- Coluna informativa "Proc. 1": estrato A1–A8 do Procedimento 1 das Diretrizes comuns da CAPES, pelo percentil do JIF (JCR 2025).
- Filtros: nacionalidade, área do periódico, acesso aberto, base de origem, conceito CAPES e aptidão PPGA.
- Texto literal das regras da ficha que baseiam os conceitos.

## Bases usadas
| Base | Versão |
|---|---|
| ABDC Journal Quality List | 2025 v3 (set/2026) |
| ABS Academic Journal Guide | AJG 2024 |
| SJR (SCImago) | 2025 |
| JCR (Clarivate) | 2025: Management, Business, Business Finance, Economics, Public Administration, Hospitality/Tourism, Sociology |
| SPELL | Impacto 5 anos sem autocitação |
| SciELO Brasil | coleção atual (30/11/2026) |
| OpenAlex | país, ISSN, site oficial, acesso aberto e APC |

## Como usar
Abra `index.html` por um servidor web (por exemplo, GitHub Pages ou `python3 -m http.server`). A página carrega `journals.json`.

## Scripts
A pasta `scripts/` tem os scripts Python usados para montar `journals.json`. Eles esperam os arquivos originais de cada base (não incluídos neste repositório).
