{\rtf1\ansi\ansicpg1252\cocoartf2870
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Projeto Complementar #1 \'97 Triagem Inicial de Risco Nutricional e L\'f3gica Algor\'edtmica\
\
Estudo pr\'e1tico em Estat\'edstica aplicada \'e0 Sa\'fade conectando l\'f3gica computacional e indicadores antropom\'e9tricos b\'e1sicos \'e0 pr\'e1tica cl\'ednica em **Nutri\'e7\'e3o Oncol\'f3gica** (com especializa\'e7\'f5es pela **USP** e pelo **S\'edrio-Liban\'eas**).\
\
## Objetivo\
Estruturar um script reproduz\'edvel em Python com vari\'e1veis, la\'e7o de repeti\'e7\'e3o, c\'e1lculos matem\'e1ticos e regras condicionais em faixas (`if / elif / else`) para organizar uma triagem inicial ilustrativa a partir de dados fict\'edcios.\
\
## Vari\'e1veis e c\'e1lculos utilizados\
- **Dados fict\'edcios de entrada:** identificador fict\'edcio (`PAC-01` a `PAC-04`), peso habitual (kg), peso atual (kg) e estatura (m).\
- **Indicadores calculados:** percentual de perda ponderal e \'cdndice de Massa Corporal ($\\text\{IMC\} = \\text\{peso\} / \\text\{altura\}^2$).\
- **Faixas l\'f3gicas ilustrativas:**\
  - Perda ponderal $\\ge 5,0\\%$: alerta alto.\
  - Perda ponderal entre $2,0\\%$ e $4,9\\%$: aten\'e7\'e3o.\
  - Perda ponderal $< 2,0\\%$: sem alerta relevante na regra did\'e1tica.\
\
## Exemplo de sa\'edda\
```text\
PAC-01 | Perda: 6.4% | IMC: 22.1 kg/m\'b2 -> Alerta alto: perda ponderal >= 5%\
PAC-02 | Perda: 2.4% | IMC: 23.6 kg/m\'b2 -> Aten\'e7\'e3o: perda ponderal entre 2% e 4,9%\
PAC-03 | Perda: 11.9% | IMC: 24.2 kg/m\'b2 -> Alerta alto: perda ponderal >= 5%\
PAC-04 | Perda: 1.5% | IMC: 21.7 kg/m\'b2 -> Sem alerta de perda ponderal relevante (< 2%)}