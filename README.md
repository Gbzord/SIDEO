# SIDE-O: Sistema Inteligente de Diagnóstico de Emissões Offshore

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/)
[![Status](https://img.shields.io/badge/Status-Framework%20de%20P&D-green.svg)]()

O **SIDE-O (Sistema Inteligente de Diagnóstico de Emissões Offshore)** é um framework computacional avançado voltado para a detecção, classificação e quantificação de emissões de gases de efeito estufa (CH₄, CO₂) em ambientes offshore. 

Diferente de abordagens tradicionais baseadas em limiares (thresholds) espectrais, o SIDE-O trata dados de sensoriamento remoto como **sistemas dinâmicos complexos**, aplicando Teoria da Informação e Machine Learning para superar o ruído de *sun-glint* e turbulência atmosférica.

---

## 🔍 O Desafio: Ruído vs. Dinâmica Deterministica
Dados orbitais sobre o oceano possuem uma baixa relação sinal-ruído (SNR). O SIDE-O resolve a incerteza inerente ao ambiente offshore através de três pilares:

1.  **Diagnóstico de Integridade:** Análise via expoente de Hurst para isolar ruído anti-persistente.
2.  **Extração de Padrões:** Codificação simbólica de **Bandt-Pompe** para revelar a estrutura causal oculta na série temporal.
3.  **Classificação Inteligente:** Mapeamento no **Plano Complexidade-Entropia (H×C)** para distinguir fenômenos estocásticos (ruído) de assinaturas determinísticas (emissões).



---

## 🏗️ Arquitetura do Pipeline

O sistema segue um pipeline integrado de 5 camadas:

1. **Aquisição:** Ingestão de dados hiperespectrais.
2. **Processamento:** Extração de métricas de entropia via `ordpy`.
3. **Inferência:** Separação de regimes usando *Gaussian Mixture Models* (GMM).
4. **Quantificação:** Regressão via *Random Forest* alimentada por coordenadas de estado dinâmico.
5. **Modelação:** Ajuste não-linear via mapa $\alpha$-Gauss-Logistic para dispersão.



---

## 🚀 Guia Rápido

### Pré-requisitos

---> pip install ordpy numpy matplotlib scipy scikit-learn pandas
    import ordpy
  # Extração das coordenadas de estado (H, C)
    h, c = ordpy.complexity_entropy(fatia_de_dados, dx=5, dy=1)
    # O par (H, C) atua como feature para o classificador GMM


📊 Resultados e Performance do modelo demonstra alta robustez em cenários de baixa SNR, com capacidade de predição de fluxo de massa apresentando um $R^2$ de até 0.97 em ambientes simulados.

--- 
     Métrica,Performance
    Precisão (Background),1.00
    Recall (Emissão),1.00
    Acurácia Geral,0.93

Desenvolvido como parte do programa de P&D (OP 3128) para inovação em monitoramento ambiental offshore.
