# Habitação em Portugal: onde ainda é acessível viver?

> Projeto de portefólio de BI (SQL · Power Query · DAX · Power BI) · 🚧 Em construção (semana 1 de 4)

## 1. O problema

O preço da habitação em Portugal subiu muito mais depressa do que os rendimentos. Um decisor (uma entidade pública ou uma imobiliária) precisa de saber, em menos de 2 minutos de navegação, **em que municípios a habitação ainda é acessível** e onde estão as melhores alternativas às grandes cidades.

Este projeto cruza preços de venda, rendas, rendimentos e alojamento local por município num relatório Power BI pensado para um utilizador sem conhecimentos técnicos.

## 2. Perguntas de negócio

| # | Pergunta | Página do relatório |
|---|----------|---------------------|
| 1 | **Taxa de esforço:** em que municípios a renda mediana pesa mais no rendimento médio das famílias? Quais passam o limiar de 35%? | Visão geral |
| 2 | **Evolução:** como evoluíram preços de venda e rendas nos últimos 5 a 10 anos? Onde subiram mais depressa do que os rendimentos? | Evolução |
| 3 | **Alojamento local:** em Lisboa e no Porto, há relação entre a densidade de AL por freguesia e o nível das rendas? | Alojamento local |
| 4 | **Alternativas:** que municípios das AM de Lisboa e do Porto têm a melhor relação entre custo e acesso a transportes? | Alternativas |
| 5 | **Simulação:** com um rendimento escolhido pelo utilizador, em que municípios a renda fica abaixo de 35% desse rendimento? | Simulador |

## 3. Principais conclusões

_A preencher no dia 18._

<!-- 3 a 5 conclusões com números + recomendações concretas + captura do relatório -->
<!-- ![Visão geral](images/visao-geral.png) -->

## 4. Relatório público e vídeo

- 🔗 Relatório interativo: _a publicar (dia 19)_
- 🎬 Vídeo de 2 minutos: _a gravar (dia 19)_

## 5. Arquitetura

```
Fontes públicas (INE, PORDATA, Inside Airbnb, dados.gov.pt)
        │  descarga manual → data/raw (nunca editado à mão)
        ▼
Limpeza (Python / Power Query) → data/clean
        ▼
Base de dados (PostgreSQL / DuckDB) → sql/schema.sql + sql/analysis.sql
        ▼
Power BI: Power Query (Staging → Dimensões → Factos) → modelo em estrela → DAX → relatório
        ▼
Power BI Service: RLS, atualização agendada, Publish to Web
```

### Fontes de dados

A tabela de municípios do INE é a referência para todos os códigos. Todas as outras fontes ligam-se a ela **pelo código, nunca pelo nome**.

| Fonte | O que retirar | Nível | Formato | Data de descarga | Ficheiro em `data/raw` |
|-------|---------------|-------|---------|------------------|------------------------|
| INE | Valor mediano das vendas por m² | Município, trimestral | CSV / Excel | _dia 2_ | |
| INE | Valor mediano das rendas por m² | Município, semestral/anual | CSV / Excel | _dia 2_ | |
| PORDATA | Ganho médio mensal | Município, anual | Excel | _dia 2_ | |
| PORDATA | População residente | Município, anual | Excel | _dia 2_ | |
| Inside Airbnb | Anúncios de Lisboa e do Porto (preço, localização, tipo) | Anúncio | CSV | _dia 2_ | |
| dados.gov.pt | Registo Nacional de Alojamento Local | Registo | CSV | _dia 2_ | |
| dados.gov.pt | Estações de transporte | Ponto | CSV / GeoJSON | _dia 2_ | |
| INE (nomenclaturas) | Códigos e nomes de municípios, distritos e NUTS | Município | CSV | _dia 2_ | |

**Registo de trocas de fonte:**

PORDATA → INE (Base de dados) para ganho médio mensal e população residente. Motivo: mesma origem dos dados, mas com códigos NUTS 2024 para ligar à tabela de municípios.

## 6. Modelo de dados

_A preencher no dia 8 (diagrama do esquema em estrela)._

- **Factos:** preços de venda, rendas, alojamento local
- **Dimensões:** Município, Região, Calendário
- Relações de um para muitos, filtro num só sentido

## 7. Limitações

## Limitações

- **Rendas de novos contratos, não de todos os contratos.** O indicador do INE mede só os contratos novos dos últimos 12 meses. Contratos antigos, geralmente mais baratos, ficam de fora, por isso o valor sobrestima a renda que a maioria dos inquilinos paga.
- **Série de rendas revista (Metodologia 2026).** Em setembro de 2026, o INE reviu toda a série de rendas desde 2020, com dados novos da Autoridade Tributária. O projeto usa só a série revista e não a compara com valores publicados antes.
- **Rendas com muitas falhas fora das cidades.** 46 municípios não têm nenhum valor de renda publicado e 57 não têm valor no trimestre mais recente, sobretudo no interior e nas ilhas, onde há poucos contratos novos. A acessibilidade pelo arrendamento cobre cerca de 250 municípios, contra 304 na compra.
- **Municípios sem preço de venda.** Corvo e Santa Cruz das Flores não têm nenhum valor publicado, e outros 36 municípios têm trimestres em falta (3,5% das células). Ficam como "sem dados" no relatório, nunca como zero.
- **Periodicidades e anos diferentes.** As vendas cobrem do 4.º T 2019 ao 2.º T 2026, as rendas do 1.º T 2020 ao 2.º T 2026, o ganho médio de 2021 a 2024 e a população de 2021 a 2025. A acessibilidade calcula-se de 2021 em diante; para 2025 e 2026 usa-se o ganho de 2024. O relatório indica sempre o ano de cada valor.
- **Ganho médio mensal por local de trabalho.** O indicador refere-se a trabalhadores por conta de outrem a tempo completo, contados no município onde trabalham e não onde vivem. Ficam de fora os independentes, os desempregados e os pensionistas. Exemplos: Castro Verde (2 346 €), Alcochete (2 498 €) e Sines (2 190 €) superam Lisboa (2 121 €) por concentrarem emprego industrial bem pago, enquanto Odivelas (1 256 €) fica muito abaixo, por muitos dos seus residentes trabalharem em Lisboa.
- **Mudança de método na população.** Desde 2021, as estimativas anuais de população do INE são de base administrativa (até 2020 assentavam nos Censos). O projeto usa a população só a partir de 2021.
- **Inside Airbnb cobre só duas áreas.** Lisboa inclui 16 municípios do distrito de Lisboa (sem a Península de Setúbal) e Porto inclui os 17 municípios da AM Porto. Cada ficheiro é um retrato de setembro de 2026 e cobre só o Airbnb (não o Booking nem outras plataformas). Para comparar o alojamento local em todo o país, usa-se o RNAL.
- **RNAL conta registos, não atividade.** Um registo de alojamento local não garante que o alojamento esteja ativo, e há atividade que não está registada. As coordenadas do RNAL são pouco fiáveis, por isso a localização usa o código de freguesia.
- **Transportes só para comboio e metro.** Há estações ferroviárias para todo o país e estações de metro para Lisboa e Porto. Autocarros, elétricos e barcos ficam de fora.
- **Códigos geográficos.** Todas as fontes do INE usam NUTS 2024. As fontes sem código (Inside Airbnb e estações IP) ligam-se pelo nome do município, através de uma tabela de correspondência verificada.

## Registo de trocas de fonte

| Data | Antes | Depois | Motivo |
|------|-------|--------|--------|
| 2026-12-04 | PORDATA (ganho médio mensal e população residente) | INE, Base de dados | Mesma origem dos dados, mas com códigos NUTS 2024 para ligar à tabela de municípios. |
| 2026-12-04 | INE, rendas anuais | INE, rendas trimestrais (Metodologia 2026) | Série mais detalhada e já revista. |
| 2026-12-04 | DGT, CAOP | (não usada) | Desnecessária: as ligações fazem-se por código ou nome de município. |

## Como abrir o projeto

1. Clonar o repositório.
2. Abrir `powerbi/habitacao-portugal.pbip` no Power BI Desktop (com a pré-visualização de ficheiros PBIP ativa).
3. _(Opcional)_ Recriar a base de dados com `sql/schema.sql` e correr `sql/analysis.sql`.

## Estrutura do repositório

```
habitacao-portugal/
├── data/raw/      # ficheiros originais, nunca alterados à mão
├── data/clean/    # dados limpos
├── sql/           # schema.sql e analysis.sql
├── powerbi/       # projeto .pbip (modelo e medidas em texto)
├── images/        # capturas e GIF do relatório
└── README.md
```

## Progresso

**Semana 1: Dados e SQL**
- [x] Dia 1: repositório, estrutura de pastas e README inicial
- [ ] Dia 2: descarregar fontes, registar datas e limitações
- [ ] Dia 3: limpeza inicial (nomes, códigos, valores em falta)
- [ ] Dia 4: criar tabelas e carregar dados
- [ ] Dia 5: primeiras 6 queries
- [ ] Dia 6: 12 queries e primeiras conclusões

**Semana 2: Modelo e DAX**
- [ ] Dia 7: Power Query em Staging, Dimensões e Factos
- [ ] Dia 8: esquema em estrela e calendário
- [ ] Dia 9: medidas base
- [ ] Dia 10: time intelligence, ranking e what-if

**Semana 3: Relatório**
- [ ] Dia 11: esboço das 5 páginas e tema de cores
- [ ] Dia 12: Visão geral e Evolução
- [ ] Dia 13: Alojamento local e Alternativas
- [ ] Dia 14: Simulador, navegação e drill-through
- [ ] Dia 15: tooltips e revisão do design

**Semana 4: Service, otimização e apresentação**
- [ ] Dia 16: publicar e configurar RLS
- [ ] Dia 17: Performance Analyzer e .pbip
- [ ] Dia 18: conclusões e recomendações
- [ ] Dia 19: vídeo e link público
- [ ] Dia 20: LinkedIn e CV

---

Dados públicos: INE, PORDATA, Inside Airbnb, dados.gov.pt. Licenças de cada fonte indicadas em `data/raw/README.md`.
