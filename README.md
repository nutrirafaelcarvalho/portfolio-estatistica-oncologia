# Projeto Complementar #1 — Triagem Inicial de Risco Nutricional e Lógica Algorítmica

Estudo prático em Estatística aplicada à Saúde conectando lógica computacional e indicadores antropométricos básicos à prática clínica em **Nutrição Oncológica** (com especializações pela **USP** e pelo **Sírio-Libanês**).

---

## Objetivo do Projeto

Estruturar um algoritmo inicial em Python para automatizar o cálculo de perda ponderal percentual, Índice de Massa Corporal (IMC) e estratificação preliminar de alertas nutricionais em uma amostra simulada de pacientes oncológicos.

O foco desta entrega é consolidar fundamentos de programação aplicada (estruturas de dados, operações aritméticas, estruturas condicionais e repetição) traduzindo regras simples de triagem clínica para código reproduzível.

---

## Raciocínio Clínico e Critérios Aplicados

Na prática clínica em Oncologia, o **IMC isolado** frequentemente mascara quadros graves de depleção muscular e desnutrição precoce — especialmente em pacientes com sobrepeso ou eutrofia aparente no início do tratamento. Por esse motivo, a **perda ponderal percentual não intencional** funciona como indicador crítico de alerta precoce para intervenção nutricional.

No algoritmo, foram adotadas três faixas de estratificação baseadas exclusivamente na variação ponderal percentual:

* **Alerta alto (`>= 5,0%`):** perda ponderal clinicamente relevante, exigindo atenção nutricional prioritária.
* **Atenção (`2,0% a 4,9%`):** perda ponderal moderada, indicando necessidade de monitoramento próximo.
* **Sem alerta relevante (`< 2,0%`):** estabilidade ponderal relativa na janela avaliada.

---

## Variáveis e Arquitetura Lógica do Script

Cada paciente fictício foi estruturado em dicionários Python dentro de uma lista iterável, contendo:

* `id`: identificador anônimo do paciente (`PAC-01` a `PAC-04`);
* `peso_habitual_kg`: peso usual antes da perda ponderal ($\text{kg}$);
* `peso_atual_kg`: peso aferido na avaliação atual ($\text{kg}$);
* `altura_m`: estatura ($\text{m}$).

O fluxo computacional executa sequencialmente:

1. **Cálculo da perda ponderal percentual:**
   $$\text{Perda (\%)} = \left(\frac{\text{Peso Habitual} - \text{Peso Atual}}{\text{Peso Habitual}}\right) \times 100$$
2. **Cálculo do IMC atual:**
   $$\text{IMC} = \frac{\text{Peso Atual}}{\text{Altura}^2}$$
3. **Classificação condicional encadeada (`if / elif / else`):** atribuição automática da faixa de alerta nutricional.
4. **Saída tabular formatada:** exibição padronizada dos indicadores calculados por paciente.

---

## Exemplo de Saída e Interpretação Clínica

Ao executar o caderno `01_triagem_risco_nutricional_logica.ipynb`, o script gera a seguinte saída:

```text
PAC-01 | Perda: 6.4% | IMC: 22.1 kg/m² -> Alerta alto: perda ponderal >= 5%
PAC-02 | Perda: 2.4% | IMC: 23.6 kg/m² -> Atenção: perda ponderal entre 2% e 4,9%
PAC-03 | Perda: 11.9% | IMC: 24.2 kg/m² -> Alerta alto: perda ponderal >= 5%
PAC-04 | Perda: 1.5% | IMC: 21.7 kg/m² -> Sem alerta de perda ponderal relevante (< 2%)
