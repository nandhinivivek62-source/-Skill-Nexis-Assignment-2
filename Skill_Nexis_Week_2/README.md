# Skill Nexis – LLM Development Week 2

## Assignment 2: Language Model Training
## Mini Project 2: Character-Level Text Generator

### Files
- `Week_2_Bigram_Language_Model.ipynb` – complete training notebook.
- `dataset.txt` – original short-text dataset prepared for this assignment and dedicated to CC0.
- `bigram_model.npz` – saved trained model weights and character vocabulary.
- `loss_history.csv` – training and validation loss checkpoints.
- `generated_samples.txt` – 3 baseline samples and 10 trained samples.

### How to run
1. Upload this folder to GitHub.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Keep `dataset.txt` in the same folder as the notebook.
4. Run all cells from top to bottom.
5. The notebook will regenerate the saved model and loss CSV.

### Model summary
- Tokenization: character-level
- Architecture: bigram language model (one previous character predicts the next character)
- Vocabulary size: 28
- Training split: 90%
- Validation split: 10%
- Optimizer: gradient descent
- Loss: cross-entropy

### Results from this run
- Initial training loss: 3.3322
- Final training loss: 2.3231
- Final validation loss: 2.5674

Note: This is a small educational model. A bigram model captures only one-character context, so generated text is not expected to be fully grammatical.
