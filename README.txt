packAi - Sustainable Packaging Recommendation
Graduation project code
=============================================

The data, product images, model weights, API keys and the LLM input files (inputs_main.json, inputs_selection.json) are not included.

computer_vision/   the computer vision models (run the notebooks in this order)
  1_data_preparation.ipynb     build the Train/Val sample, labels and leakage checks
  2_train_convnext.ipynb       train ConvNeXt-Base (Kaggle, GPU): main search, additional tuning and prediction with the chosen run
  2_train_swin.ipynb           train Swin-Base (Kaggle, GPU): main search, additional tuning and prediction with the chosen run
  2_train_clip.ipynb           train CLIP ViT-B/16 (Kaggle, GPU): main search, additional tuning and prediction with the chosen run
  3_ensemble_and_test.ipynb    average the probabilities of the three models and evaluate

llm/               the LLM experiments with prompt V6 (Colab)
  4_llm_experiments.ipynb      all the LLM code and all the experiments: model selection (Claude and GPT, 45 products), Experiments 1 and 2 (90 products) and run 2 (needs this folder on Google Drive)
  5_evaluation.ipynb           analysis and comparison of the LLM runs: model selection, Experiment 1 against 2, variation between runs, effect of the CV outputs
  Component_2_Master_Prompt_V6_edited_clean.docx   the prompt
  Unified_Output_JSON_Schema_V6_1.json             the output schema

Notes
- The paths in the code point to the machines we used (D:/EMMa/..., Kaggle, Google Drive). Change them to run somewhere else.
- LLM runs cost money. Nothing is sent unless SEND = True in the notebook.
