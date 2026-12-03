# Projeto Complementar #1 — Triagem Inicial de Risco Nutricional e Lógica Algorítmica

Estudo prático em Estatística aplicada à Saúde conectando lógica computacional e indicadores antropométricos básicos à prática clínica em **Nutrição Oncológica** (com especializações pela **USP** e pelo **Sírio-Libanês**).

## Objetivo
Estruturar um script reproduzível em Python com variáveis, laço de repetição, cálculos matemáticos e regras condicionais em faixas (`if / elif / else`) para organizar uma triagem inicial ilustrativa a partir de dados fictícios.

## Variáveis e cálculos utilizados
- **Dados fictícios de entrada:** identificador fictício (`PAC-01` a `PAC-04`), peso habitual (kg), peso atual (kg) e estatura (m).
- **Indicadores calculados:** percentual de perda ponderal e Índice de Massa Corporal ($\text{IMC} = \text{peso} / \text{altura}^2$).
- **Faixas lógicas ilustrativas:**
  - Perda ponderal $\ge 5,0\%$: alerta alto.
  - Perda ponderal entre $2,0\%$ e $4,9\%$: atenção.
  - Perda ponderal $< 2,0\%$: sem alerta relevante na regra didática.

## Exemplo de saída
PAC-01 | Perda: 6.4% | IMC: 22.1 kg/m² -> Alerta alto: perda ponderal >= 5%

PAC-02 | Perda: 2.4% | IMC: 23.6 kg/m² -> Atenção: perda ponderal entre 2% e 4,9%

PAC-03 | Perda: 11.9% | IMC: 24.2 kg/m² -> Alerta alto: perda ponderal >= 5%

PAC-04 | Perda: 1.5% | IMC: 21.7 kg/m² -> Sem alerta de perda ponderal relevante (< 2%)

## Limitações clínicas e éticas
Este estudo utiliza dados fictícios com finalidade didática. Regras condicionais simples e indicadores isolados **não substituem** a avaliação nutricional completa, a contextualização oncológica nem o julgamento clínico individualizado.
