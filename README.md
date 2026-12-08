# Portal de Dados de Araranguá — PyAnalytics

Código do [Portal de Dados de Araranguá](https://saude-ararangua.streamlit.app), o painel público de saúde do **PyAnalytics** (UFSC — Campus Araranguá). A história do portal e o que mudou desde a primeira versão estão no [histórico de 2026](https://github.com/ProjetoExtensaoPyAnalytics/.github/blob/main/historico/2026.md). Este README trata de **como o código funciona**.

---

## Bases

| Base | Fonte e recorte | Arquivo em `data/processed/` | URL |
|---|---|---|---|
| Mortalidade (SIM) | DATASUS, óbitos de residentes de Araranguá (`CODMUNRES = 420140`) | `sim_sc_processado_analitico.partNNN.csv` | `/sim` |
| Medicamentos | Dispensação na rede municipal (desde ago/2025) e REMUME | `dispensacao_analitico.csv`, `remume.csv` | `/medicamentos` |
| Vacinação | Aplicações de vacinas, fev a jun/2026 | `vacinas_analitico.csv` | `/vacinas` |

A população por bairro (`ararangua_bairros_ibge_censo2022_normalizacao.csv`, Censo IBGE 2022) é usada nas taxas por habitante.

**Stack:** Python 3.12 · Streamlit · pandas · Plotly

---

## Como rodar

Na **raiz do repositório**:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Ou, no Linux/macOS, `./run.sh`: cria o `.venv` se faltar, instala as dependências e sobe o portal em [http://localhost:8501](http://localhost:8501) (porta alterável com `PORTA=8502 ./run.sh`).

### Deploy (Streamlit Community Cloud)

Repositório `ProjetoExtensaoPyAnalytics/AppStreamlit_2026`, ramo `main`, arquivo principal `app.py`, endereço `saude-ararangua`. Escolha **Python 3.12** em *Advanced settings*: o Cloud ignora o `runtime.txt`.

---

## Mapa do site

| URL | Página |
|---|---|
| `/` | Início: destaques e atalhos para as bases |
| `/sobre` | Sobre o PyAnalytics |
| `/sim` | Hub da Mortalidade |
| `/medicamentos` | Hub de Medicamentos |
| `/vacinas` | Hub de Vacinação |

Cada análise abre no hub da sua base com `?tema=<slug>`, porque o Streamlit não aceita subcaminhos como `/sim/retrato`:

| Base | Temas (`?tema=`) |
|---|---|
| SIM | `retrato`, `evitavel`, `onde-morrem`, `violentas`, `materna` |
| Medicamentos | `busca`, `tempo`, `destaques`, `bairro-cc`, `perfis`, `custos` |
| Vacinação | `tempo`, `destaques`, `bairros`, `estrategias`, `doses`, `origem`, `lotes` |

As URLs antigas (`/retrato`, `/evitavel`, …) redirecionam para `/sim?tema=…`. O parâmetro `?escuro=1` abre em modo escuro.

---

## Estrutura de pastas

```
├── app.py               # Entrada: páginas, header, drawer, footer
├── catalog.py           # Catálogo de bases e temas (NavItem, slugs, busca)
├── navigation.py        # Registro das páginas, links e troca de página
├── run.sh               # Sobe o portal localmente
├── requirements.txt / runtime.txt
├── assets/              # Logo
├── styles/              # theme.css (claro) e dark.css (escuro)
├── components/          # Peças de UI: header, drawer, cards, plot, tema...
├── views/               # Páginas: home, sobre, hubs e uma view por análise
├── charts/              # Figuras Plotly, uma por análise
├── data/                # Leitura, preparação e KPIs de cada base
│   └── processed/       # CSVs usados pelo app
├── scripts/
│   └── split_sim_csv.py # Divide o CSV do SIM em partes de ~40 MB
└── .cache/              # Lookups baixados (CID-10, municípios, CBO, população); fora do Git
```

**Convenção de nomes:** os arquivos de cada base usam o mesmo prefixo nas três camadas, `sim_`, `med_` ou `vac_`. Por exemplo, a análise de bairros das vacinas é `views/vac_bairros.py` + `charts/vac_bairros.py`, e os dados vêm de `data/load_vacinas.py` + `data/prepare_vac.py`.

---

## Fluxo de execução

```
app.py
  ├─ set_page_config + inject_theme()     # CSS claro (+ escuro se ativo)
  ├─ register(páginas)                    # ids do catálogo → st.Page
  ├─ st.navigation(..., position="hidden")
  ├─ render_header()
  ├─ pg.run()                             # home, sobre ou hub da base
  │     └─ hub lê ?tema= e chama a view da análise
  ├─ render_footer()
  └─ render_drawer()                      # só com o menu aberto
```

As views não leem CSV direto: passam por `data/` (`load_*` com `@st.cache_data`, depois `prepare_*` e `kpis_*`).

---

## Camada de dados

| Base | Leitura | Preparação / KPIs |
|---|---|---|
| SIM | `load_sim.py` (lê as partes em sequência e filtra Araranguá) | `prepare_sim_*.py`, `kpis.py`, `ranking.py`, `decode.py`, `lookups.py` |
| Medicamentos | `load_dispensacao.py`, `load_remume.py` | `prepare_med.py`, `kpis_med.py`, `kpis_remume.py`, `med_busca.py`, `med_perfis_map.py` |
| Vacinação | `load_vacinas.py` | `prepare_vac.py`, `kpis_vac.py`, `vac_nomes.py` |

Os caminhos de todos os arquivos ficam em `data/paths.py`.

**CSV do SIM em partes:** o arquivo completo passa de 100 MB, limite do GitHub. Por isso ele fica em partes de ~40 MB, e o CSV único está no `.gitignore`. Para regenerar as partes:

```bash
python scripts/split_sim_csv.py
```

---

## Como adicionar uma análise

1. **Catálogo:** novo `NavItem` em `TOPICS_SIM`, `TOPICS_MED` ou `TOPICS_VAC` (`catalog.py`). Ele aparece no hub, no drawer e na busca. Para Medicamentos e Vacinação, inclua também o slug em `slug_med` / `slug_vac`.
2. **Dados:** preparação em `data/prepare_<base>*.py`.
3. **Gráficos:** funções em `charts/<base>_<tema>.py` que retornam a figura e o texto de leitura.
4. **View:** `views/<base>_<tema>.py` com `def render() -> None`.
5. **Hub:** registrar o slug no dicionário `_TEMAS` de `views/sim_hub.py`, `med_hub.py` ou `vac_hub.py`.

---

## Interface

- A navegação nativa e a `st.sidebar` do Streamlit ficam **ocultas**. Quem navega é o **header fixo** (menu, Sobre, Início, busca e tema) e o **drawer**, um `st.container` com `position: fixed` aberto pelo menu (☰).
- **Tema claro/escuro** (`components/tema.py`): guardado em `st.session_state.tema_escuro`, no cookie `pya_tema` e no parâmetro `?escuro=1`, para sobreviver à troca de página e ao F5. Os gráficos acompanham o tema por `charts/theme.py`.
- Estilos em `styles/theme.css` (claro) e `styles/dark.css` (injetado só no escuro). Classes CSS usam o prefixo `pya-` ou `.st-key-*` (keys do Streamlit).

---

## Boas práticas do código

- Funções **pequenas**, com uma responsabilidade e docstring curta em português.
- Views **não** carregam CSV nem calculam KPIs: isso fica em `data/`.
- Preferir `st.container(key=...)` + CSS `.st-key-*` a manipular o DOM.
- Não usar `st.sidebar`: o menu é o drawer.

---

## Problemas comuns

| Sintoma | Causa provável | Ação |
|---|---|---|
| Página de dados com erro de arquivo | CSV ausente em `data/processed/` | Conferir os arquivos da tabela de bases |
| Import quebrado | Rodou fora da raiz | `streamlit run app.py` na raiz do repositório |
| Dados antigos depois de trocar um CSV | Cache do Streamlit | Menu do app → *Clear cache*, ou reiniciar |
| Texto escuro no modo escuro | Gráfico sem o tema aplicado | Exibir via `components/plot.py` |
| Pathname `render` duplicado | Página sem `url_path` | Definir `url_path` único em `app.py` |
| Python errado no deploy | Cloud ignora `runtime.txt` | Escolher 3.12 em *Advanced settings* |

---

Projeto de extensão **PyAnalytics — UFSC Campus Araranguá**. Dados públicos; código pensado para leitura e contribuição.
