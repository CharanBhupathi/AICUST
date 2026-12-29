# AICUST — Context-Aware E-Commerce Support Chatbot

An NLP-based e-commerce customer support prototype that combines **DistilBERT intent classification** with rule-based responses, mock order lookup, and conversational context.

AICUST explores how transformer-based NLP can help automate common customer support queries, from order tracking to refunds and cancellations.

## Key Features

- **Intent Classification:** Predicts customer query categories using a fine-tuned DistilBERT model.
- **Confidence Scores:** Displays the model's confidence for predicted intents.
- **Order Lookup:** Extracts order IDs and retrieves information from a mock order dataset.
- **Contextual Memory:** Remembers the previous order ID and detected intent during a conversation.
- **Support Workflows:** Handles order status, delivery, payment, cancellation, refund, and feedback queries.
- **Small Talk:** Supports basic greetings, thanks, and conversational interactions.

## Technology Stack

| Area | Technologies |
|---|---|
| Language | Python |
| NLP Model | DistilBERT |
| Deep Learning | PyTorch |
| NLP Framework | Hugging Face Transformers |
| Data Processing | Pandas, NumPy |
| ML Utilities | Scikit-learn |
| Visualization | Matplotlib |
| Environment | Google Colab, Jupyter Notebook |

## Dataset

The repository includes a processed e-commerce customer query dataset.

- **Total records:** 23,874
- **Features:** 5 columns
- **Intent categories:** 9

Categories include:

`ACCOUNT`, `CANCEL`, `DELIVERY`, `FEEDBACK`, `INVOICE`, `ORDER`, `PAYMENT`, `REFUND`, and `SHIPPING`.

A separate mock order dataset contains 20 sample orders for demonstrating order-related support workflows.

## Model and Workflow

The project uses `distilbert-base-uncased` as its pretrained language model.

The development workflow includes:

1. Dataset preparation and cleaning.
2. Category encoding using LabelEncoder.
3. Text tokenization using DistilBERT.
4. Fine-tuning the sequence classification model.
5. Intent prediction with confidence scores.
6. Connecting predictions to rule-based chatbot responses.
7. Demonstrating order lookup and conversational context.

## Project Structure

```text
AICUST/
│
├── AI_CS.ipynb
├── AICUST_REPORT.pdf
├── ecom_final_dataset.csv
├── mock_user_orders.csv
├── label_encoder.pkl
├── requirements.txt
├── README.md
│
└── Performance/
    ├── Accuracytable.png
    ├── architecture.jpg
    ├── class-distribution.png
    ├── confusion-matrix.png
    ├── f1-scores.png
    └── Losscurve.png
```

## Performance Visualizations

The repository includes visualizations documenting the model development and evaluation.

### Model Architecture

![Model Architecture](Performance/architecture.jpg)

### Class Distribution

![Class Distribution](Performance/class-distribution.png)

### Confusion Matrix

![Confusion Matrix](Performance/confusion-matrix.png)

### Training Loss

![Training Loss](Performance/Losscurve.png)

Additional accuracy and F1-score visualizations are available in the `Performance/` directory.

## Setup

Clone the repository:

```bash
git clone https://github.com/CharanBhupathi/AICUST.git
cd AICUST
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook using Jupyter or Google Colab:

```bash
jupyter notebook AI_CS.ipynb
```

**Note:** The notebook was developed using Google Colab and Google Drive paths. Update dataset and model paths when running in a different environment.

The fine-tuned model checkpoint is not included in this repository. Run the appropriate training cells to generate the checkpoint before executing the chatbot demonstration.

## Project Scope

AICUST is an academic prototype demonstrating NLP-based intent classification and context-aware customer support workflows.

- Order information is retrieved from sample mock data.
- Responses are generated through predefined rules and templates.
- No live e-commerce platform, payment gateway, or order management API is connected.
- The project is not deployed as a production customer support service.

## Future Improvements

- Integrate live e-commerce REST APIs.
- Expand multilingual query understanding.
- Improve contextual dialogue handling.
- Build a web-based chatbot interface.
- Explore more advanced response-generation approaches.

---

**Built as an exploration of transformer-based NLP and intelligent customer support automation.**