# Homework: Enhancing the Sentiment Analysis Model

## 1. GRU vs LSTM
- Test Accuracy GRU: ...
- Test Accuracy LSTM: ...
- Observasi: ...

## 2. Bidirectional LSTM
- Test Accuracy: ...
- Insight: Bidirectional membaca konteks dua arah → lebih peka dalam sentiment.

## 3. Stacked LSTM
- Test Accuracy: ...
- Observasi: trade-off antara kapasitas (lebih dalam) vs overfitting & training time.

# Homework Submission: Enhancing the Sentiment Analysis Model

## 1. GRU vs LSTM
**Result:**
- GRU Test Accuracy: **0.8588**
- LSTM Baseline Accuracy: slightly below this value (from the original notebook).

**Explanation:**
- The GRU (Gated Recurrent Unit) achieved comparable accuracy to the LSTM model with a simpler architecture.
- GRUs train faster and are less computationally heavy than LSTMs because they have fewer gates.
- Validation loss showed signs of overfitting after ~epoch 3, even though training accuracy continued to improve.

**Insight:**
- GRUs are a good alternative to LSTMs, especially when efficiency and speed are important.
- Early stopping and dropout could help stabilize validation performance.

---

## 2. Bidirectional LSTM
**Result:**
- Bidirectional LSTM Test Accuracy: **0.8552**

**Explanation:**
- The Bidirectional LSTM achieved similar performance to the GRU, but training was noticeably slower.
- Validation accuracy peaked at epoch 2 (~0.855) but did not improve significantly in later epochs.
- Overfitting was observed as training accuracy kept increasing while validation accuracy plateaued.

**Insight:**
- Bidirectional LSTMs are beneficial for sentiment analysis because they capture context in both forward and backward directions, which helps interpret word order and dependencies.
- However, this model comes with higher training costs and still risks overfitting with small datasets.

---

## 3. Stacked LSTM
**Result:**
- Stacked LSTM Test Accuracy: **0.8492**

**Explanation:**
- The deeper architecture (two LSTM layers) did not outperform GRU or Bidirectional LSTM.
- Training accuracy reached ~0.96, but validation accuracy fluctuated between 0.85–0.87, and validation loss increased steadily.
- This indicates stronger overfitting: the model memorized training data without improving generalization.

**Insight:**
- Deeper LSTMs can capture more complex sequential patterns but require larger datasets and stronger regularization to realize their benefits.
- For smaller datasets like IMDB, a stacked LSTM adds computational cost without significant gains.

---

## 📊 Comparison Table

| Model              | Test Accuracy | Training Speed | Generalization | Notes |
|--------------------|---------------|----------------|----------------|-------|
| GRU                | **0.8588**    | Fast           | Good           | Efficient, fewer parameters |
| Bidirectional LSTM | 0.8552        | Slow           | Moderate       | Better context, but prone to overfitting |
| Stacked LSTM       | 0.8492        | Slowest        | Weak           | Overfits quickly, no accuracy improvement |

---

## 🎯 Overall Conclusion
- **Best performing in this setup:** GRU (balanced accuracy and efficiency).  
- **Bidirectional LSTM** offers conceptual advantages for context-heavy tasks but needs careful regularization.  
- **Stacked LSTM** was not effective here due to dataset size and overfitting.  

**Final Insight:**  
When working with small to medium-sized text datasets, simpler architectures (like GRU) often perform as well or better than more complex ones. Advanced models (Bidirectional, Stacked) require larger datasets and stronger regularization techniques to show their advantages.

