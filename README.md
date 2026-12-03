{\rtf1\ansi\ansicpg1252\cocoartf2870
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Projeto Complementar #2 \'97 An\'e1lise Explorat\'f3ria de Registros Hospitalares de C\'e2ncer\
\
## Vis\'e3o geral\
\
Este projeto representa uma etapa inicial e pr\'e1tica do portf\'f3lio de Estat\'edstica Aplicada e Ci\'eancia de Dados em Sa\'fade, conectada \'e0 Nutri\'e7\'e3o Oncol\'f3gica.\
\
O objetivo \'e9 desenvolver uma an\'e1lise descritiva simples, transparente e reproduz\'edvel a partir de dados p\'fablicos do Registro Hospitalar de C\'e2ncer (RHC), consultados por meio do IntegradorRHC, do Instituto Nacional de C\'e2ncer (INCA).\
\
Nesta etapa, o foco est\'e1 na organiza\'e7\'e3o dos dados, na confer\'eancia dos totais, no agrupamento de categorias e na cria\'e7\'e3o de visualiza\'e7\'f5es b\'e1sicas.\
\
O projeto n\'e3o pretende realizar uma an\'e1lise cl\'ednica individual, estimar a incid\'eancia populacional de c\'e2ncer ou avaliar diretamente o risco nutricional dos pacientes.\
\
## Pergunta do projeto\
\
Como se distribuem os registros hospitalares anal\'edticos de c\'e2ncer, em 2024, segundo a localiza\'e7\'e3o tumoral e o sexo, considerando os registros de mama, colorretal, pulm\'e3o, est\'f4mago e es\'f4fago?\
\
## Objetivo\
\
Descrever a distribui\'e7\'e3o dos registros hospitalares por:\
\
- localiza\'e7\'e3o tumoral;\
- sexo;\
- n\'famero absoluto de registros;\
- frequ\'eancia relativa dentro do recorte analisado.\
\
## Fonte dos dados\
\
Os dados foram consultados no Tabulador Hospitalar do IntegradorRHC:\
\
- **Fonte:** Instituto Nacional de C\'e2ncer (INCA);\
- **Sistema:** Registro Hospitalar de C\'e2ncer \'97 IntegradorRHC;\
- **Tipo de tabulador:** Hospitalar;\
- **Per\'edodo:** 2024;\
- **Tipo de caso:** Anal\'edtico;\
- **Abrang\'eancia:** hospitais participantes, todas as unidades federativas e todos os munic\'edpios dispon\'edveis na consulta.\
\
Fonte oficial:\
\
https://irhc.inca.gov.br/RHCNet/\
\
## Recorte analisado\
\
Foram selecionadas cinco localiza\'e7\'f5es tumorais:\
\
- mama;\
- colorretal;\
- pulm\'e3o;\
- est\'f4mago;\
- es\'f4fago.\
\
A categoria **colorretal** foi constru\'edda pela soma dos registros de:\
\
- c\'f3lon \'97 C18;\
- jun\'e7\'e3o retossigmoidiana \'97 C19;\
- reto \'97 C20.\
\
O recorte final cont\'e9m **17.784 registros hospitalares anal\'edticos**.\
\
## Estrutura dos dados\
\
| Vari\'e1vel | Descri\'e7\'e3o | Tipo |\
|---|---|---|\
| `localizacao_original` | Categoria original apresentada na consulta do RHC | Categ\'f3rica |\
| `feminino` | N\'famero de registros do sexo feminino | Quantitativa discreta |\
| `masculino` | N\'famero de registros do sexo masculino | Quantitativa discreta |\
| `total` | Soma dos registros femininos e masculinos | Quantitativa discreta |\
| `localizacao_tumoral` | Grupo anal\'edtico criado no projeto | Categ\'f3rica |\
| `percentual_total` | Percentual da localiza\'e7\'e3o dentro do recorte | Quantitativa cont\'ednua |\
\
## Etapas da an\'e1lise\
\
O notebook foi organizado nas seguintes etapas:\
\
1. cria\'e7\'e3o da tabela inicial;\
2. verifica\'e7\'e3o da consist\'eancia dos totais;\
3. classifica\'e7\'e3o das localiza\'e7\'f5es tumorais;\
4. agrupamento dos registros colorretais;\
5. ordena\'e7\'e3o dos grupos;\
6. c\'e1lculo das frequ\'eancias relativas;\
7. gera\'e7\'e3o das tabelas finais;\
8. cria\'e7\'e3o dos gr\'e1ficos;\
9. salvamento das figuras e da tabela resumida.\
\
## Resultados descritivos\
\
| Localiza\'e7\'e3o tumoral | Feminino | Masculino | Total | Percentual do recorte |\
|---|---:|---:|---:|---:|\
| Mama | 7.423 | 84 | 7.507 | 42,21% |\
| Colorretal | 2.452 | 2.660 | 5.112 | 28,74% |\
| Pulm\'e3o | 1.515 | 1.470 | 2.985 | 16,78% |\
| Est\'f4mago | 598 | 913 | 1.511 | 8,50% |\
| Es\'f4fago | 124 | 545 | 669 | 3,76% |\
| **Total** | **12.112** | **5.672** | **17.784** | **100,00%*** |\
\
\\* O total corresponde a 100% do recorte. A soma dos percentuais individuais arredondados resulta em 99,99%.\
\
## Leitura descritiva\
\
No recorte analisado, os registros de c\'e2ncer de mama apresentaram o maior n\'famero absoluto, seguidos pelos registros colorretais e pulmonares.\
\
A categoria colorretal apresentou distribui\'e7\'e3o pr\'f3xima entre os sexos. Os registros de pulm\'e3o tamb\'e9m apresentaram valores semelhantes entre feminino e masculino.\
\
Os registros de est\'f4mago e es\'f4fago foram mais numerosos entre os pacientes do sexo masculino. Os registros de mama foram predominantemente femininos, embora tamb\'e9m tenham sido identificados registros masculinos.\
\
Essas observa\'e7\'f5es s\'e3o exclusivamente descritivas. Elas n\'e3o devem ser interpretadas como estimativas de risco individual, causalidade, incid\'eancia populacional ou impacto nutricional direto.\
\
## Rela\'e7\'e3o com a Nutri\'e7\'e3o Oncol\'f3gica\
\
A an\'e1lise organiza um panorama inicial dos registros hospitalares segundo localiza\'e7\'e3o tumoral e sexo. Esse tipo de descri\'e7\'e3o pode ajudar a formular perguntas futuras sobre planejamento de estudos e organiza\'e7\'e3o de an\'e1lises em Nutri\'e7\'e3o Oncol\'f3gica.\
\
Entretanto, o recorte utilizado n\'e3o cont\'e9m vari\'e1veis cl\'ednicas e nutricionais como:\
\
- peso;\
- perda ponderal;\
- \'edndice de massa corporal;\
- ingest\'e3o alimentar;\
- sintomas de impacto nutricional;\
- massa muscular;\
- for\'e7a muscular;\
- inflama\'e7\'e3o;\
- toxicidade do tratamento;\
- desfechos nutricionais.\
\
Portanto, os resultados n\'e3o permitem afirmar que uma determinada localiza\'e7\'e3o tumoral apresenta maior risco de desnutri\'e7\'e3o, sarcopenia, caquexia, disfagia ou perda de massa muscular.\
\
## Limita\'e7\'f5es\
\
- Os dados s\'e3o provenientes de registros hospitalares, n\'e3o de uma amostra populacional geral.\
- O n\'famero de registros n\'e3o representa necessariamente o n\'famero total de casos novos no Brasil.\
- A participa\'e7\'e3o dos hospitais depende da cobertura e da atualiza\'e7\'e3o dos registros dispon\'edveis no sistema.\
- A an\'e1lise se refere ao ano de 2024 e aos casos classificados como anal\'edticos.\
- A tabela foi estruturada a partir da sa\'edda exibida pelo sistema, pois o download direto n\'e3o estava dispon\'edvel.\
- O recorte cont\'e9m sete linhas originais, agrupadas em cinco localiza\'e7\'f5es tumorais.\
- A categoria colorretal foi criada pela soma dos c\'f3digos C18, C19 e C20.\
- A faixa et\'e1ria foi inicialmente planejada, mas o tabulador n\'e3o retornou suas categorias de forma v\'e1lida.\
- N\'e3o foram realizados testes de hip\'f3tese, an\'e1lises de associa\'e7\'e3o, modelagem multivariada ou infer\'eancia estat\'edstica.\
- Os resultados n\'e3o devem ser generalizados para todos os pacientes com c\'e2ncer ou para a popula\'e7\'e3o brasileira.\
\
## Reprodutibilidade\
\
O notebook utilizado nesta etapa \'e9:\
\
```text\
02_analise_exploratoria_inca.ipynb}