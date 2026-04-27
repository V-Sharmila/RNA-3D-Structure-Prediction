# RNA-3D-Structure-Prediction

## Overview
This project focuses on predicting the **3D structure of RNA molecules** using deep learning techniques. The model takes RNA sequences as input and generates corresponding 3D structural coordinates.

Understanding RNA structure is essential because its function depends on its spatial conformation.

---

## Features
- Predicts RNA 3D structure from sequence  
- Uses RNA-FM embeddings for enhanced representation  
- Geometry-aware learning approach  
- Evaluation metrics:
  - RMSD (Root Mean Square Deviation)
  - lDDT (Local Distance Difference Test)
  - Mean Torsion Angle Error  

---

## Methodology
1. **Input Processing**  
   RNA sequences are converted into embeddings using RNA-FM.

2. **Model Architecture**  
   A deep learning model processes embeddings to predict 3D coordinates.

3. **Prediction**  
   Outputs spatial coordinates representing RNA structure.

4. **Evaluation**  
   Performance is measured using structural similarity metrics.

---

## Project Structure
```
RNA-3D-Structure-Prediction/
│── data/
│── models/
│── embeddings/
│── training/
│── evaluation/
│── results/
│── utils/
│── README.md
│── requirements.txt
```

---

## Installation
```bash
git clone https://github.com/your-username/RNA-3D-Structure-Prediction.git
cd RNA-3D-Structure-Prediction
pip install -r requirements.txt
```

---

## Usage

### Train
```bash
python train.py
```

### Predict
```bash
python predict.py --sequence "ACGU..."
```

### Evaluate
```bash
python evaluate.py
```

---

## Results
| Metric | Value |
|--------|------|
| RMSD | 24.885092 |
| lDDT | 0.604167 |
| Torsion Angle Error | 63.017548 |

---

## Applications
- Drug discovery  
- RNA therapeutics  
- Structural biology  

---

## Tech Stack
- Python  
- PyTorch / TensorFlow  
- NumPy, SciPy  

---

## License
MIT License
