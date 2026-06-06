# Visualização de Dados
> **UniSENAI** | **Curso:** Ciência de Dados e Inteligência Artificial (CDIA)  
> **Unidade Curricular:** Business Intelligence (BI) e Data Visualization (DV)  
> **Turma:** GR GRCD 2025/1 M1 | **Data de Entrega:** 07/06/2026

---

## 🎯 Objetivo do Projeto

O objetivo deste projeto é identificar visualizações de dados inadequadas ou enganosas encontradas na internet, analisar criticamente seus problemas estruturais e de comunicação com base em conceitos consagrados de *Data Visualization*, e desenvolver versões corrigidas e amplamente melhoradas utilizando códigos Python reproduzíveis.

---

## 🧠 Conceitos Teóricos Aplicados

A análise crítica e a reformulação dos gráficos foram fundamentadas nos seguintes pilares:

| Conceito | Definição |
| :--- | :--- |
| **Decluttering** | Remoção de elementos visuais redundantes ou desnecessários que não agregam informação (gridlines excessivas, bordas pesadas, sombras e eixos redundantes). |
| **Data-Ink Ratio** | Proporção entre a "tinta" usada para representar os dados e a tinta total do gráfico. Quanto maior a proporção, mais eficiente e limpo é o gráfico (Tufte, 1983). |
| **SNR (Signal-to-Noise Ratio)** | Relação entre a informação útil (sinal) e os elementos visuais que distraem ou poluem o gráfico (ruído). |
| **Design Teórico** | Escolha estratégica de cores, tipografia, hierarquia visual coerente e adequação correta do tipo de gráfico para a natureza do dado. |

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

O projeto foi totalmente desenvolvido em ambiente de Notebooks Python, utilizando as seguintes ferramentas para manipulação e visualização de dados:

* **Python 3.10+**
* **Matplotlib** (e o módulo `matplotlib.patches`)
* **NumPy**
* **Pandas**

---

## 📊 Estrutura e Casos Analisados

O código está estruturado para reproduzir tanto a falha original (gráficos enganosos/ruins) quanto a solução ideal (gráficos melhorados), abordando casos reais conhecidos na literatura e na mídia:

1. **Eixo Y Truncado (Caso Fox News, 2012):** Correção de eixos distorcidos que criavam falsas impressões de abismos numéricos nas alíquotas de imposto de renda dos EUA.
2. **Gráficos de Pizza/Rosca Inadequados:** Substituição de visualizações tridimensionais ou saturadas por alternativas que respeitam a percepção visual do cérebro humano.
3. **Erros de Escala e Proporção:** Ajustes de distorções visuais provocadas por más escolhas de escalas de mensuração.

---

## 📁 Arquivos Gerados pelo Script

Ao executar o código-fonte, o script exporta automaticamente os seguintes painéis e imagens comparativas:
* `grafico1_original.png` / `grafico1_melhorado.png`
* `grafico2_original.png` / `grafico2_melhorado.png`
* `grafico3_original.png` / `grafico3_melhorado.png`
* `grafico4_original.png` / `grafico4_melhorado.png`
* `painel_comparativo_final.png` (Mosaico completo com todas as comparações de antes e depois)

---

## 🚀 Como Executar o Projeto

1. Certifique-se de ter o Python e as dependências instaladas:
   ```bash
   pip install matplotlib numpy pandas notebook