

# ☕ Projeto Cafeteria: Prevendo Vendas com Azure Machine Learning

Este projeto foi desenvolvido como parte do bootcamp da DIO, com o objetivo de criar um modelo de Machine Learning para prever a quantidade de vendas de café com base na temperatura ambiente.

O projeto utiliza o **Azure Machine Learning Studio (Designer)** para criar, treinar e avaliar um modelo de regressão, e documenta o processo de tentativa de implantação de um ponto de extremidade em tempo real.

## 🎯 Objetivo

O cenário do projeto é o de uma cafeteria que percebe uma forte correlação entre a temperatura do dia e a venda de cafés. Vender muito em dias quentes gera desperdício, e vender pouco em dias frios gera perda de oportunidade.

O objetivo é usar a Regressão Linear para prever o número de `Vendas_Cafe` com base na `Temperatura_C`.

## 🛠️ Tecnologias Utilizadas

* **Cloud:** Microsoft Azure
* **Serviço de ML:** Azure Machine Learning Studio (Workspace)
* **Ferramenta:** Azure ML Designer (Interface Visual)
* **Modelo:** Regressão Linear (Linear Regression)
* **Bibliotecas (conceituais):** Pandas (para os dados), Scikit-learn (para o modelo)

## 📊 O Processo

O fluxo de trabalho foi dividido em quatro etapas principais:

### 1. Criação e Upload do Dataset

Para este projeto, um dataset personalizado (`cafeteria.csv`) foi criado com 100 linhas de dados fictícios, mas realistas. O dataset contém duas colunas:

* `Temperatura_C`: A temperatura em Celsius (Nossa *feature* ou X).
* `Vendas_Cafe`: A quantidade de cafés vendidos (Nosso *label* ou Y).

Este arquivo foi então carregado para o Azure ML como um **Ativo de Dados (Data Asset)** chamado "Cafes".

<img width="1102" height="652" alt="{65CD1E33-D071-4805-B4BE-52BFAE06F61D}" src="https://github.com/user-attachments/assets/956b6d7a-6a39-4414-91cc-85a71012c7b2" />


### 2. Treinamento do Modelo (Azure ML Designer)

Utilizando a interface visual do **Designer**, um pipeline de treinamento foi construído:

1.  **Dados:** O dataset `Cafes` foi arrastado para o pipeline.
2.  **Seleção:** Foi usado o componente "Select Columns in Dataset" para garantir que apenas `Temperatura_C` e `Vendas_Cafe` fossem usados.
3.  **Divisão:** O componente "Split Data" foi usado para dividir os dados (80% para treino, 20% para teste).
4.  **Modelo:** Foi selecionado o algoritmo **Linear Regression**.
5.  **Treinamento:** O componente "Train Model" foi configurado para treinar o modelo, prevendo a coluna `Vendas_Cafe`.
6.  **Pontuação e Avaliação:** Os componentes "Score Model" e "Evaluate Model" foram usados para aplicar o modelo treinado aos dados de teste e verificar seu desempenho.

O pipeline foi executado com sucesso, treinando um modelo funcional.

<img width="1133" height="643" alt="{AE860AFA-EDD2-48B1-A311-8412600FA141}" src="https://github.com/user-attachments/assets/c8808061-0a7e-460b-ba26-51bcb38c7e67" />


### 3. Resultados do Treinamento

O modelo foi treinado com sucesso e, como esperado, encontrou uma forte **correlação negativa** entre as variáveis: quanto maior a temperatura, menor a venda de cafés.


<img width="420" height="598" alt="{61C36B65-7CEB-415E-8569-7FF0B59A81AF}" src="https://github.com/user-attachments/assets/02ec2f8a-2d4f-4e0a-a7ed-9a8e2c7b9b37" />

### 4. O Desafio: Falha na Implantação (Deploy)

O passo final do projeto era implantar o modelo treinado como um **Ponto de Extremidade em Tempo Real (Real-time Endpoint)**.

O processo de implantação **falhou repetidamente**.
<img width="777" height="622" alt="{5E7D7E43-CA57-42C3-8455-6472E244A6D8}" src="https://github.com/user-attachments/assets/93220f1c-48ed-4410-a58c-7001f5b0b215" />

#### Diagnóstico do Problema

A investigação da falha levou a uma jornada de diagnóstico pelas configurações da conta do Azure:

1.  **Erro Inicial (`SubscriptionNotRegistered`):** O primeiro erro indicava que vários "Provedores de Recursos" (como `Microsoft.MachineLearningServices`, `Microsoft.KeyVault`, `Microsoft.OperationalInsights`, etc.) não estavam registrados na assinatura.
    * **Solução:** Esses provedores foram encontrados e registrados manualmente no painel de "Assinaturas" do Portal do Azure.

2.  **Erro Final (Falha na Cota):** Mesmo após registrar todos os provedores, a implantação continuou falhando. A investigação nos logs de implantação do Portal do Azure levou à descoberta do problema raiz na tela de **"Uso + cotas"**.
    * A implantação de um endpoint em tempo real requer a alocação de vCPUs de uma família específica (ex: `Standard DSv2 Family vCPUs`).
    * Na Assinatura Gratuita (Free Trial), o limite (cota) para esta família de VMs estava travado em **`0 de 0`**.
  

3.  **O Bloqueio:** Ao tentar solicitar um aumento de cota (mesmo que para 1 ou 2 vCPUs), o portal do Azure bloqueou a ação com a seguinte mensagem:

> **"Não qualificado para ajuste de cota. Azure subscription 1 não está qualificado para ajuste de cota. Considere atualizar sua assinatura."**
<img width="1117" height="379" alt="{AF4B9969-480C-437C-94F7-28E32D359190}" src="https://github.com/user-attachments/assets/997dee9a-d427-45cf-a681-e2969e130bdf" />
<img width="713" height="145" alt="image" src="https://github.com/user-attachments/assets/9c06a6c7-b7e0-4f97-9419-bc228774369c" />
<img width="1048" height="509" alt="image" src="https://github.com/user-attachments/assets/c4435e27-e41c-46ef-a485-6d7cfe9c78fc" />
<img width="1019" height="408" alt="image" src="https://github.com/user-attachments/assets/779dfa50-f9a6-4caf-be05-40396a0fe45c" />

## 🏁 Conclusão

Este projeto demonstrou com sucesso todo o fluxo de criação, upload de dados e **treinamento** de um modelo de Regressão Linear usando o Azure ML Designer.

O objetivo principal de **"treinar um modelo"** foi alcançado.

No entanto, o objetivo de **"implantar o modelo"** foi bloqueado por uma limitação de plataforma imposta pela Microsoft nas Assinaturas de Teste Gratuito (Free Trial), que proíbem o ajuste de cotas de vCPU para os serviços de inferência.

Este projeto, portanto, não apenas cumpriu o objetivo de ML, mas também serviu como uma valiosa lição sobre o diagnóstico de erros de implantação e a compreensão das limitações de recursos e cotas em ambientes de nuvem.
