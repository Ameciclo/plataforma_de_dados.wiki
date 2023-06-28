# Plataforma de Dados Ameciclo

Bem-vindo à wiki da plataforma de dados da Associação Metropolitana de Ciclistas do Recife (Ameciclo). Esta wiki contém informações, documentos e pesquisas relacionadas à Ameciclo e seus projetos, incluindo o índice de desenvolvimento cicloviário, a pesquisa de perfil e observatórios em construção.

## Contagens de ciclistas

As contagens de ciclistas são realizadas regularmente pela Ameciclo em diferentes pontos da cidade de Recife. Essas contagens têm como objetivo obter dados quantitativos e qualitativos sobre o volume de ciclistas em determinadas vias ou locais específicos. 

## Índice de Desenvolvimento Cicloviário

O índice de desenvolvimento cicloviário é uma medida que avalia o progresso das políticas e infraestruturas cicloviárias em Recife. Ele fornece uma visão geral do cenário atual, identifica áreas de melhoria e auxilia no planejamento de ações futuras. Os dados utilizados no índice são coletados tanto da Ameciclo quanto de fontes do poder público.

## Pesquisa de Perfil

A pesquisa de perfil é um levantamento realizado pela Ameciclo para entender o perfil dos ciclistas em Recife. Ela visa obter informações demográficas, padrões de uso da bicicleta, desafios enfrentados e expectativas dos ciclistas em relação à infraestrutura cicloviária. A pesquisa é realizada periodicamente e os resultados são disponibilizados nesta plataforma.

## Documentos e pesquisas

Nesta seção, você encontrará diversos documentos relacionados à Ameciclo, como relatórios, estudos e políticas. Os documentos abordam uma variedade de tópicos, incluindo mobilidade urbana, segurança viária, planejamento cicloviário e muito mais.

## Observatórios (em Construção)

Atualmente, estamos desenvolvendo três observatórios para fornecer análises mais aprofundadas sobre temas específicos relacionados à mobilidade por bicicleta em Recife. Os observatórios em construção são:

### Plano Diretor Cicloviário
Este observatório analisará o Plano Diretor Cicloviário de Recife, destacando os avanços da estrutura. Os dados utilizados serão coletados do poder público e de outras fontes relevantes.

### Violência no Trânsito
O observatório de violência no trânsito fornecerá insights sobre acidentes envolvendo ciclistas em Recife. Serão analisadas estatísticas, fatores contribuintes e medidas de prevenção, com o objetivo de promover a segurança dos ciclistas.

### Infrações de Trânsito no Recife
Este observatório investigará as infrações de trânsito relacionadas aos ciclistas, incluindo estacionamento irregular, ultrapassagens perigosas e desrespeito às sinalizações. Os dados serão coletados de bases de dados coletivas e fontes relevantes.

# Organização
O frontend está sendo programado em NextJS v13.
O backend varia de cada um dos dados:
* Contagens - banco de dados próprio em PostgreSQL
* IDECICLO - banco de dados próprio em PostgreSQL
* Pesquisa Perfil  - banco de dados próprio em PostgreSQL armazenado na Vercel
* Documentos - Strapi
* Observatório Cicloviário - Openstreetmaps
* Observatório da Violência - dados abertos da PCR e do DATASUS colocados em servidores próprios na Vercel em PostgreSQL
* Observatório Infrações - dados abertos da PCR e do DATASUS colocados em servidores próprios na Vercel em PostgreSQL