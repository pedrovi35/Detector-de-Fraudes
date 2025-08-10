

```markdown
# 🛡️ Detecção de Fraudes

Este projeto implementa um modelo de **Machine Learning** para detectar transações fraudulentas usando redes neurais artificiais (MLP - Multi-Layer Perceptron).  
O objetivo é identificar padrões em dados financeiros que possam indicar fraude.

---

## 📌 Funcionalidades
- Leitura e tratamento de dados (`fraudes.csv`)
- Remoção de colunas irrelevantes
- Codificação de variáveis categóricas (`One-Hot Encoding`)
- Normalização de valores numéricos (`StandardScaler`)
- Treinamento de um modelo de rede neural (`MLPClassifier`)
- Avaliação do modelo com métricas de classificação

---

## 📂 Estrutura do Projeto
```

Deteccao\_de\_Fraudes.ipynb   # Notebook principal
fraudes.csv                 # Base de dados utilizada
README.md                   # Este arquivo

````

---

## 🛠️ Tecnologias Utilizadas
- Python 3.x
- Pandas
- Scikit-learn
- Jupyter Notebook

---

## 🚀 Como Executar
1. **Clone o repositório**
   ```bash
   git clone https://github.com/seuusuario/seurepositorio.git
   cd seurepositorio
````

2. **Instale as dependências**

   ```bash
   pip install -r requirements.txt
   ```

3. **Execute o notebook**

   ```bash
   jupyter notebook Deteccao_de_Fraudes.ipynb
   ```

---

## 📊 Resultados

O modelo gera um **Relatório de Classificação** com métricas como:

* Precisão (*Precision*)
* Revocação (*Recall*)
* F1-Score

---

## 📜 Licença

Este projeto é de uso livre para fins educacionais.

