# IB2AD0 Data Science and Generative AI: Directed Learning

Notebooks from the Warwick Business School module IB2AD0 (Data Science and Generative AI), worked through in Google Colab. Each notebook is the course notebook with every cell run and my exercise work added at the end.

## Notebooks

| Notebook | Topic | Exercise |
| --- | --- | --- |
| [2.02 Joining DataFrames](2_02_Joining_DataFrames.ipynb) | Combining dataframes with `merge` | Compared left, inner, right and outer joins and what each keeps or drops |
| [2.03 Calculated Fields, Indexing and Subsetting](2_03_Calculated_Fields_Indexing_and_Subsetting.ipynb) | Calculated columns and filtering rows | Added a markup column to the product data and subset orders under 20 pounds |
| [2.04 Transforms and Concatenation](2_04_Transforms_and_Concatenation.ipynb) | Transforming and stacking data from an Excel file with several sheets | Compared mean and median monthly sales by location |
| [2.05 Exploratory Data Analysis](2_05_Exploratory_Data_Analysis.ipynb) | A full EDA on a student performance dataset | None, run end to end |
| [3.0X Statistical Exploratory Data Analysis](3_0X_Statistical_Exploratory_Data_Analysis.ipynb) | Statistical exploratory data analysis | None, run end to end |
| [4.01 Decision Trees](4_01_Decision_Trees.ipynb) | Decision trees tuned with randomised search | Re-tuned for macro recall (macro recall 0.91) and wrote up the result |
| [4.01 Linear Regression](4_01_Linear_Regression_%28statistics_vs_machine_learning%29.ipynb) | Linear regression as statistics versus machine learning | None, run end to end |
| [4.02 Logistic Regression](4_02_Logistics_Regression.ipynb) | Logistic regression for classification | None, run end to end |
| [5.02 Modelling Hackathon](5_02_Modelling_Hackathon.ipynb) | Predicting whether a student passes | Compared tuned logistic regression, random forest and gradient boosting on macro F1; logistic regression scored best. On accuracy none beat always predicting pass (0.71 against about 0.74), on macro F1 all did (0.55 to 0.62 against about 0.42), and the 28-row test set is too small to separate them |
| [6.01 Logistic Regression in PyTorch](6_01_logistic_regression_in_pytorch.ipynb) | Logistic regression built in PyTorch | None, run end to end |
| [6.02 DNN 101](6_02_DNN_101.ipynb) | A first deep neural network for regression | Trained for 1,000 epochs and compared network architectures against linear regression; results vary between runs because no random seed is set |
| [6.03 ML in Practice](6_03_ML_in_practice.ipynb) | Machine learning in practice | None, run end to end |
| [6.X Fundamental Math for Deep Learning](6_X_fundamental_math_for_DL.ipynb) | Maths behind deep learning | None, run end to end |
| [7.X The Illustrated Self-Attention](7_X_illustrated_self_attention_.ipynb) | Self-attention | None, run end to end. The tutorial is based on an article by Raimi Karim, with the Colab made by Manuel Romero; I ran it and did not write it |

## Still to add

5.01 Random Forest and GBDT needs the credit dataset from the module site. 7.01 Convolutional Neural Networks needs a Kaggle API key and 8.01 Transformer Backbone and Finetuning needs a Hugging Face token, which I need to set up myself.

## Notes

- The datasets (`fake_sales.xlsx`, `students.csv` and `students_two.csv`) come from the module and are not included here.
- AI use: the exercise code was generated with Gemini in Colab, using prompts. I ran the code and checked it against the notebook outputs. Where a prompt was used, it is quoted in the notebook.
