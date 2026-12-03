# Projeto Complementar #1 — Triagem Inicial de Risco Nutricional e Lógica Algorítmica

Estudo prático em Estatística Aplicada à Saúde conectando lógica computacional e indicadores antropométricos básicos à prática clínica em Nutrição Oncológica (especializações pelo Hospital das Clínicas da Faculdade de Medicina da USP — HCFMUSP e pelo Instituto de Ensino e Pesquisa do Hospital Sírio-Libanês).

## Objetivo do Projeto

Estruturar um algoritmo inicial em Python para automatizar o cálculo de perda ponderal percentual, Índice de Massa Corporal (IMC) e estratificação preliminar de alertas nutricionais em uma amostra simulada de pacientes oncológicos.

O foco desta entrega é consolidar fundamentos de programação aplicada (estruturas de dados, operações aritméticas, estruturas condicionais e repetição), traduzindo regras simples de triagem clínica para código reproduzível.

## Raciocínio Clínico e Critérios Aplicados

Na prática clínica em Nutrição Oncológica, uma única medida antropométrica isolada não é suficiente para caracterizar o estado nutricional do paciente. O IMC isolado frequentemente mascara quadros graves de depleção muscular e desnutrição precoce — podendo permanecer dentro da faixa considerada adequada mesmo diante de perda ponderal não intencional, redução da ingestão alimentar ou comprometimento da massa muscular.

Por esse motivo, a perda ponderal percentual não intencional funciona como indicador crítico de alerta precoce para intervenção nutricional, devendo ser avaliada em conjunto com peso habitual, sintomas de impacto nutricional, ingestão alimentar, capacidade funcional e composição corporal (*Clinical Nutrition*, 2016).

No algoritmo, foram adotadas três faixas de estratificação baseadas exclusivamente na variação ponderal percentual:

* **Alerta alto (>= 5,0%):** perda ponderal clinicamente relevante, exigindo atenção nutricional prioritária.
* **Atenção (2,0% a 4,9%):** perda ponderal moderada, indicando necessidade de monitoramento próximo.
* **Sem alerta relevante (< 2,0%):** estabilidade ponderal relativa na janela avaliada.

## Variáveis e Arquitetura Lógica do Script

Cada paciente fictício foi estruturado em dicionários Python dentro de uma lista iterável, contendo:

* `id`: identificador anônimo do paciente (`PAC-01` a `PAC-04`);
* `peso_habitual_kg`: peso usual antes da perda ponderal (kg);
* `peso_atual_kg`: peso aferido na avaliação atual (kg);
* `altura_m`: estatura (m).

O fluxo computacional executa sequencialmente:

1. **Cálculo da perda ponderal percentual:** `Perda (%) = ((Peso Habitual - Peso Atual) / Peso Habitual) * 100`
2. **Cálculo do IMC atual:** `IMC = Peso Atual / (Altura ** 2)`
3. **Classificação condicional encadeada (`if` / `elif` / `else`):** atribuição automática da faixa de alerta nutricional.
4. **Saída tabular formatada:** exibição padronizada dos indicadores calculados por paciente.

## Exemplo de Saída e Interpretação Clínica

Ao executar o caderno `01_triagem_risco_nutricional_logica.ipynb`, o script gera a seguinte saída:

PAC-01 | Perda: 6.4% | IMC: 22.1 kg/m² -> Alerta alto: perda ponderal >= 5%

PAC-02 | Perda: 2.4% | IMC: 23.6 kg/m² -> Atenção: perda ponderal entre 2% e 4,9%

PAC-03 | Perda: 11.9% | IMC: 24.2 kg/m² -> Alerta alto: perda ponderal >= 5%

PAC-04 | Perda: 1.5% | IMC: 21.7 kg/m² -> Sem alerta de perda ponderal relevante (< 2%)

Na amostra simulada, `PAC-01` (6,4%) e `PAC-03` (11,9%) apresentam IMC dentro da faixa considerada normal/eutrófica (`22,1 kg/m²` e `24,2 kg/m²`), mas registram perdas ponderais expressivas que exigem atenção clínica prioritária — evidenciando por que o IMC isolado não deve ser usado como único parâmetro de triagem.

## Fundamentação Clínica e Limitações Metodológicas

Em adultos com câncer, uma perda de peso superior a 5% em seis meses é reconhecida como um importante critério fenotípico de alerta. Entretanto, esse achado não deve ser interpretado isoladamente nem utilizado como sinônimo de depleção muscular: a confirmação do comprometimento muscular requer métodos específicos, como tomografia computadorizada (TC), bioimpedância elétrica (BIA), densitometria por dupla emissão de raios X (DXA) ou medidas antropométricas validadas (*Journal of Clinical Oncology*, 2023).

* **Limitação do cálculo automatizado:** rotinas de variação ponderal e estratificação quantitativa organizam critérios objetivos e aumentam a reprodutibilidade da triagem, mas não substituem a avaliação clínica individualizada, não avaliam diretamente o intervalo temporal de ocorrência da perda nem confirmam isoladamente sarcopenia ou depleção de massa magra.

## Referências

* **Clinical Nutrition (2016):** diretrizes e fundamentos sobre avaliação nutricional integrada e abordagem clínica em oncologia.
* **Journal of Clinical Oncology (2023):** recomendações e critérios de avaliação do estado nutricional, perda ponderal e massa muscular em pacientes oncológicos.
