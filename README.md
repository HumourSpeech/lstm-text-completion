# LSTM Text Completion

A deep learning project that uses Long Short-Term Memory (LSTM) neural networks to generate and complete text based on Shakespeare's Hamlet.

## Project Overview

This project implements a text completion model using LSTM neural networks trained on William Shakespeare's "Hamlet". The model learns the patterns and style of Shakespearean text to generate coherent text completions and predictions.

## Features

- **Text Preprocessing**: Tokenization and sequence preparation for LSTM training
- **LSTM Model**: Deep learning model for text generation and completion
- **Interactive Experiments**: Jupyter notebook with step-by-step implementation
- **Shakespeare Dataset**: Training on the complete text of Hamlet

## Dataset

The project uses `hamlet.txt`, which contains the complete text of William Shakespeare's "The Tragedie of Hamlet" from 1599. This classic text provides rich linguistic patterns for the model to learn from.

## Project Structure

```
lstm text completion/
├── experiments.ipynb    # Main Jupyter notebook with LSTM implementation
├── hamlet.txt          # Shakespeare's Hamlet text dataset
├── requirements.txt    # Python dependencies
└── README.md          # This file
```

## Installation

1. Clone or download this repository
2. Create a virtual environment (recommended):
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```
3. Install the required dependencies:
   ```powershell
   pip install -r requirements.txt
   ```

## Requirements

The project uses the following main libraries:
- **TensorFlow 2.17.0**: Deep learning framework for LSTM implementation
- **NumPy**: Numerical computing
- **Pandas**: Data manipulation and analysis
- **Scikit-learn**: Machine learning utilities
- **NLTK**: Natural language processing tools
- **Matplotlib**: Visualization
- **Streamlit**: Web application framework (for future deployment)

## Usage

1. Open the Jupyter notebook:
   ```powershell
   jupyter notebook experiments.ipynb
   ```
2. Run the cells sequentially to:
   - Load and preprocess the Hamlet text
   - Create n-gram sequences for training
   - Build and train the LSTM model
   - Generate text completions

## Model Architecture

The LSTM model includes:
- Text tokenization and sequence creation
- Input sequence padding for consistent dimensions
- LSTM layers for learning sequential patterns
- Dense output layer for next word prediction

## Results

The trained model can:
- Generate text in Shakespearean style
- Complete partial sentences or phrases
- Predict the next word(s) given a sequence of input words

## Current Status

✅ Project initialized with Git repository  
✅ Virtual environment set up  
✅ Dependencies installed  
✅ Data preprocessing implemented  
✅ LSTM model training in progress  

## Future Enhancements

- [ ] Model hyperparameter tuning
- [ ] Web interface using Streamlit
- [ ] Different text generation strategies (temperature sampling, beam search)
- [ ] Training on additional Shakespeare works
- [ ] Model evaluation metrics

## Contributing

Feel free to fork this repository and submit pull requests for any improvements.

## License

This project is for educational purposes. The text of Hamlet is in the public domain.

---

*Generated text completions using LSTM neural networks trained on Shakespeare's timeless masterpiece.*