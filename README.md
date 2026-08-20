# Who Survived the Titanic?

![Who Survived the Titanic — Building a Decision Tree Classifier](Who%20Survived%20the%20Titanic%20\(cover\).png)

## 🇬🇧 English

### Overview

**Who Survived the Titanic?** explores how Machine Learning can be used to predict passenger survival on the Titanic through a **Decision Tree classification model**.

The project follows a complete supervised Machine Learning workflow, from exploratory data analysis and preprocessing to model validation, evaluation, and interpretation.

Rather than focusing solely on predictive performance, the project emphasizes methodological correctness and model interpretability, showing how a relatively simple model can produce reliable predictions while revealing the variables most strongly associated with passenger survival.

### Machine Learning Workflow

The project includes:

- Exploratory Data Analysis (EDA) to identify survival patterns and relevant features;
- handling of missing values using training-set statistics;
- preprocessing of numerical and categorical variables;
- encoding of categorical features;
- train, validation, and test splitting to prevent data leakage;
- Decision Tree depth tuning using the validation set;
- evaluation through Accuracy, Precision, Recall, Confusion Matrix, and Classification Report;
- feature importance analysis to interpret the model's predictions.

The selected **Decision Tree with depth 5** achieved approximately **0.80 validation accuracy** and **0.81 test accuracy**, substantially outperforming the baseline of approximately **0.62**.

Feature importance analysis identified **Sex** as the strongest predictor, followed by **Age** and **Pclass**, while the port of embarkation had considerably less influence.

### Dataset

The project uses passenger demographic and travel information from the Titanic dataset, including variables such as **Sex, Age, Pclass, Embarked, and Survived**.

> 📄 [View the Dataset](titanic_sub.csv)

### Notebook

The Jupyter Notebook contains the complete Machine Learning workflow, including data exploration, preprocessing, model training, validation, evaluation, and interpretation.

> 📓 [Open the Notebook](TitanicMLI.ipynb)

### Presentation

> 🇬🇧 [View the Presentation in English](Who%20Survived%20the%20Titanic%20(ENG).pdf)
>   
> 🇮🇹 [View the Presentation in Italian](Who%20Survived%20the%20Titanic%20(ITA).pdf)

### Technologies

`Python` · `Jupyter Notebook` · `Pandas` · `Scikit-learn` · `Matplotlib` · `Seaborn`

---

## 🇮🇹 Italiano

### Panoramica

**Who Survived the Titanic?** esplora come il Machine Learning possa essere utilizzato per prevedere la sopravvivenza dei passeggeri del Titanic attraverso un modello di classificazione **Decision Tree**.

Il progetto segue un workflow completo di Machine Learning supervisionato, dall'analisi esplorativa e dal preprocessing fino alla validazione, valutazione e interpretazione del modello.

L'obiettivo non è concentrarsi esclusivamente sulla performance predittiva, ma anche sulla correttezza metodologica e sull'interpretabilità del modello, mostrando come un algoritmo relativamente semplice possa produrre previsioni affidabili e fornire insight sui fattori associati alla sopravvivenza.

### Workflow di Machine Learning

Il progetto comprende:

- Exploratory Data Analysis (EDA) per individuare pattern di sopravvivenza e feature rilevanti;
- gestione dei valori mancanti utilizzando statistiche calcolate sul training set;
- preprocessing delle variabili numeriche e categoriche;
- encoding delle feature categoriche;
- suddivisione in training, validation e test set per prevenire data leakage;
- tuning della profondità del Decision Tree attraverso il validation set;
- valutazione tramite Accuracy, Precision, Recall, Confusion Matrix e Classification Report;
- analisi della feature importance per interpretare le predizioni del modello.

Il **Decision Tree con profondità 5** selezionato raggiunge circa **0,80 di accuracy sul validation set** e **0,81 sul test set**, superando nettamente la baseline di circa **0,62**.

L'analisi della feature importance identifica **Sex** come principale variabile predittiva, seguita da **Age** e **Pclass**, mentre il porto di imbarco mostra un'influenza decisamente inferiore.

### Dataset

Il progetto utilizza dati demografici e relativi al viaggio dei passeggeri del Titanic, includendo variabili come **Sex, Age, Pclass, Embarked e Survived**.

> 📄 [Visualizza il Dataset](titanic_sub.csv)

### Notebook

Il Jupyter Notebook contiene l'intero workflow di Machine Learning: esplorazione dei dati, preprocessing, training, validazione, valutazione e interpretazione del modello.

> 📓 [Apri il Notebook](TitanicMLI.ipynb)

### Presentazione

> 🇬🇧 [Visualizza la Presentazione in Inglese](Who%20Survived%20the%20Titanic%20(ENG).pdf)
>  
> 🇮🇹 [Visualizza la Presentazione in Italiano](Who%20Survived%20the%20Titanic%20(ITA).pdf)

### Tecnologie

`Python` · `Jupyter Notebook` · `Pandas` · `Scikit-learn` · `Matplotlib` · `Seaborn`
