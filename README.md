# 🧠 RNN & LSTM Sentiment Analysis

> **Turning words into numbers, numbers into patterns, and patterns into sentiment.**

A Deep Learning project that explores how **Recurrent Neural Networks (RNN)** and **Long Short-Term Memory (LSTM)** networks can understand sequential text and perform **binary sentiment classification**.

---

## 🚀 Project at a Glance

```text
Raw Text
   │
   ▼
🧹 Text Cleaning
   │
   ▼
🔤 Tokenization
   │
   ▼
📏 Sequence Padding
   │
   ▼
🧩 Word Embedding
   │
   ├───────────────┐
   ▼               ▼
🔁 RNN           🧠 LSTM
   │               │
   └───────┬───────┘
           ▼
      Dense + Sigmoid
           │
           ▼
   😊 Positive / 😞 Negative
```

---

## 🎯 What This Project Does

The project takes text as input and predicts its sentiment.

For example:

| Input | Prediction |
|---|---|
| `This movie was amazing!` | 😊 Positive |
| `The movie was boring.` | 😞 Negative |
| `I really enjoyed this product.` | 😊 Positive |

The main goal is not only to build a classifier, but also to understand **how sequential neural networks process language**.

---

## 🧪 Models

### 🔁 Simple RNN

The RNN processes text sequentially and maintains information from previous time steps.

```text
Embedding
    ↓
SimpleRNN
    ↓
Dense
    ↓
Sigmoid
```

### 🧠 LSTM

LSTM improves upon traditional RNNs by using **gates and a cell state** to retain useful information for longer sequences.

```text
Embedding
    ↓
LSTM
    ↓
Dense
    ↓
Sigmoid
```

### Why compare them?

```text
RNN
 └── Simple sequential memory
          ↓
       Short-term patterns

LSTM
 └── Gated memory
          ↓
       Long-term dependencies
```

This comparison helps demonstrate why LSTM is generally more effective when important information appears far earlier in a sequence.

---

## 🧹 Data Preprocessing Pipeline

Before the text reaches the neural network:

**1. Missing Values**  
Check and handle missing records.

**2. Duplicate Records**  
Identify and remove duplicate records where appropriate.

**3. Text Cleaning**  
Normalize and clean the textual content.

**4. Tokenization**  
Convert words into numerical token IDs.

Example:

```text
"I love this movie"

        ↓

[12, 45, 8, 91]
```

**5. Padding**

Different sentences have different lengths, so sequences are padded:

```text
[12, 45, 8]
[12, 45, 8, 91, 32]

        ↓

[12, 45, 8, 0, 0]
[12, 45, 8, 91, 32]
```

---

## 📊 Current Experiment Results

### 🔁 RNN

| Metric | Result |
|---|---:|
| Test Loss | **0.7752** |
| Test Accuracy | **51.08%** |
| Best Validation Loss | **0.7732** |
| Best Validation Accuracy | **50.78%** |

> ⚠️ The current RNN performance is close to random classification, so further experimentation and debugging are required.

### 🧠 LSTM

LSTM results will be added after the final LSTM experiment.

---

## 🔍 Model Analysis

The project also examines:

- Training vs validation accuracy
- Training vs validation loss
- Test performance
- Predicted label distribution
- Model generalization
- Overfitting / underfitting

For example, the current RNN prediction distribution was:

```text
Negative : 16,971
Positive :  8,029
```

This distribution is useful for checking whether the model is producing a strong class bias.

---

## 🛠️ Tech Stack

```text
🐍 Python
📊 Pandas
🔢 NumPy
🧠 TensorFlow / Keras
📈 Matplotlib
📐 Scikit-learn
📓 Jupyter Notebook
```

---

## 📁 Project Structure

```text
RNN-LSTM-Sentiment-Analysis/
│
├── 📂 data/
│   └── dataset.csv
│
├── 📂 models/
│   ├── rnn_model.keras
│   └── lstm_model.keras
│
├── 📂 notebooks/
│   └── sentiment_analysis.ipynb
│
├── 📂 src/
│   ├── preprocessing.py
│   ├── train_model.py
│   └── evaluate_model.py
│
├── 📄 requirements.txt
├── 📄 .gitignore
└── 📄 README.md
```

> Adjust the structure according to the actual files in the repository.

---

## ⚡ Installation

### 1️⃣ Clone the repository

```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd RNN-LSTM-Sentiment-Analysis
```

### 2️⃣ Create a virtual environment

```bash
python -m venv .venv
```

### 3️⃣ Activate the environment

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**Windows CMD:**

```cmd
.venv\Scripts\activate
```

### 4️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

Train the model:

```bash
python src/train_model.py
```

Evaluate the model:

```bash
python src/evaluate_model.py
```

Or open:

```text
notebooks/sentiment_analysis.ipynb
```

and execute the notebook step by step.

---

## 🧠 Key Deep Learning Concepts

This project covers several important NLP and Deep Learning concepts:

```text
NLP
 │
 ├── Text Preprocessing
 ├── Tokenization
 ├── Sequence Padding
 ├── Word Embeddings
 │
 └── Sequential Models
       │
       ├── RNN
       │
       └── LSTM
             │
             ├── Cell State
             ├── Forget Gate
             ├── Input Gate
             └── Output Gate
```

---

## 💡 What I Learned

Through this project, I explored how a neural network can process language as a **sequence rather than independent words**.

The project helped me understand:

- Why text needs numerical representation
- How tokenization works
- Why padding is required
- How embeddings represent words
- How RNNs maintain sequential information
- Why vanilla RNNs struggle with long-term dependencies
- How LSTM addresses this problem
- How model performance should be evaluated
- How prediction distributions can reveal model problems

---

## 🔮 Future Improvements

The next version of this project can include:

- [ ] Bidirectional LSTM
- [ ] GRU
- [ ] Dropout & regularization
- [ ] Hyperparameter tuning
- [ ] Pre-trained embeddings
- [ ] Attention mechanism
- [ ] Transformer architecture
- [ ] BERT-based sentiment classification
- [ ] Better handling of class imbalance
- [ ] Detailed error analysis
- [ ] Deployment using Streamlit / FastAPI

---

## 🏆 Final Goal

The long-term goal is to evolve this project from a basic **RNN/LSTM experiment** into a complete NLP pipeline and eventually compare traditional recurrent architectures with modern **Attention and Transformer-based models**.

```text
RNN
 ↓
LSTM
 ↓
Bi-LSTM
 ↓
Attention
 ↓
Transformer
 ↓
BERT 🚀
```

---

## 👨‍💻 Author

### **Prabhash Verma**

**M.Tech — Data Science**

Exploring **Machine Learning • Deep Learning • NLP • Transformers**

---

## ⭐ If You Find This Project Useful

Feel free to ⭐ the repository and explore the code!

> **Learn → Experiment → Debug → Improve → Repeat.**
