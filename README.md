<p align="center"><a href="README.en.md">English</a> | <strong>Português (Brasil)</strong></p>

# Mapa dos Ipês — Goiânia

> **Citizen Science · Geospatial Data · Urban Ecology**

**English summary:** A citizen-science platform for mapping urban ipê trees and recording flowering observations in Goiânia, Brazil. Remote-sensing research is exploratory; satellite-based flowering detection is not an operational feature.

**[Abrir aplicação](https://mapa-dos-ipes.vercel.app)** · [Arquitetura](docs/ARQUITETURA.md) · [Documentação científica](docs/PESQUISA.md) · [Exploração Sentinel-2](research/README.md)

## Visão geral

O Mapa dos Ipês é um MVP de ciência cidadã para mapear árvores, registrar observações fotográficas, explorar a cidade em um mapa e construir um histórico temporal da floração. Os registros passam por moderação antes de serem publicados.

Uma **árvore** é uma entidade persistente, enquanto cada **observação** é um evento temporal. Aprovação para exibição pública não constitui, por si só, validação botânica ou científica.

## Apresentação visual

![Imagem de apresentação do Mapa dos Ipês, recurso gráfico existente no aplicativo](public/og.png)

O projeto combina um mapa participativo com o registro e a revisão de observações botânicas. As fotografias abaixo são **referências ilustrativas do guia de espécies**, não registros enviados por moradores de Goiânia nem evidências de floração atual. Os créditos e licenças individuais estão em [Fontes visuais](docs/guia/FONTES_VISUAIS.md) e [Licenças](docs/guia/LICENCAS.md).

| Ipê-amarelo — flor | Ipê-rosa — flor | Ipê-roxo — flor |
|:--:|:--:|:--:|
| ![Fotografia de referência de flor de ipê-amarelo](public/guia/amarelo-flor.webp) | ![Fotografia de referência de flor de ipê-rosa](public/guia/rosa-flor.webp) | ![Fotografia de referência de flor de ipê-roxo](public/guia/roxo-flor.webp) |
| Forest & Kim Starr · CC BY 3.0 | Forest & Kim Starr · CC BY 3.0 | João Medeiros · CC BY 2.0 |

### Como os dados fluem

```mermaid
flowchart LR
    A["Observação e foto"] --> B["Validação e moderação"]
    B --> C["Registro aprovado"]
    C --> D["Mapa e galeria pública"]
    C --> E["Histórico temporal da árvore"]
    E -. "investigação futura, não operacional" .-> F["Exploração Sentinel-2"]
```

A hipótese de sensoriamento remoto é uma linha de estudo separada do produto publicado. Nenhum resultado científico ou detecção automática é presumido no diagrama.

## Funcionalidades e escopo

- Mapa interativo, exploração espacial e cadastro fotográfico de observações.
- Galeria, histórico por árvore e fluxo de moderação.
- Persistência espacial em PostgreSQL/PostGIS, autenticação e armazenamento de imagens pelo Supabase.
- Infraestrutura preparada para análise geoespacial e pesquisa futura.

**Não implementados como funcionalidades operacionais:** identificação automática de espécies por IA, previsão de florada, detecção satelital de floração e rotas otimizadas. Não há resultados científicos de classificação por satélite disponíveis neste projeto.

## Tecnologias

Next.js 16, React 19, TypeScript, Tailwind CSS, MapLibre GL, Supabase (PostgreSQL, PostGIS, Auth e Storage), Vitest e Playwright. A aplicação utiliza rotas de servidor Node.js e implantação na Vercel.

## Instalação

**Requisito:** Node.js 22.12+ e npm. É necessária a configuração de ambiente de desenvolvimento e dos serviços externos utilizados.

```bash
git clone https://github.com/gustavobernardo1/mapa-dos-ipes.git
cd mapa-dos-ipes
npm ci
cp .env.example .env.local
# Preencha .env.local com as credenciais de desenvolvimento apropriadas.
npm run dev
```

Acesse `http://127.0.0.1:3000`. O backend padrão de dados é Supabase; o backend local somente deve ser selecionado explicitamente para desenvolvimento e testes. **Nunca publique credenciais ou informações pessoais em commits.** Consulte [Banco](docs/BANCO.md), [Arquitetura](docs/ARQUITETURA.md) e [Segurança](docs/SEGURANCA.md) antes de preparar os serviços.

## Qualidade e testes

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

Há também `npm run test:e2e` (requer ambiente configurado) e `npm run check` (agrega lint, typecheck, testes e build). **Esta atualização documental não executou nem atestou a aprovação desses comandos.**

## Pesquisa exploratória: sensoriamento remoto

Uma hipótese de pesquisa é investigar possíveis assinaturas espectrais e temporais da floração dos ipês urbanos nas imagens Sentinel-2. O notebook [`sentinel2_exploracao.ipynb`](research/sentinel2_exploracao.ipynb) prepara consultas ao catálogo STAC, uso da máscara de nuvens e exploração das bandas B04/B08 e do NDVI.

Essa frente **ainda não produziu resultados com dados reais**. Pixels de 10 metros podem combinar árvores, solo, sombras, edifícios e copas vizinhas; NDVI não comprova floração nem identifica espécie. Qualquer inferência exigirá amostras verificadas, controles, análise de incerteza e validação independente. Veja [metodologia](docs/PESQUISA.md) e [notas exploratórias](research/README.md).

## Documentação

- [Produto e escopo](docs/PRODUTO.md)
- [Arquitetura](docs/ARQUITETURA.md)
- [Banco de dados](docs/BANCO.md)
- [Segurança e privacidade](docs/SEGURANCA.md)
- [Ciência cidadã e pesquisa](docs/PESQUISA.md)
- [Exploração Sentinel-2](research/README.md)

## Licenciamento e dados

Não há arquivo de licença geral `LICENSE` na raiz deste repositório. A publicação do código não equivale a autorização automática para seu reuso. Fotografias e registros de participantes também exigem avaliação específica de direitos, consentimento, privacidade e proveniência.
