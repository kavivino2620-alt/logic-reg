

Logistic Regression from Scratch

📌 Project Overview
This project implements Logistic Regression using NumPy without relying on scikit-learn’s built-in model. It demonstrates:
- Gradient descent optimization
- Binary cross-entropy loss
- Evaluation metrics (accuracy, precision, recall)
- Visualizations of loss convergence and decision boundary

The goal is to provide a clear, step-by-step understanding of how logistic regression works under the hood.

---

⚙️ Steps Implemented
1. Data Generation  
   - Synthetic binary classification dataset using make_classification  
   - Normalization of features  
   - Train-test split  

2. Sigmoid Function  
   - Maps linear outputs to probabilities between 0 and 1  

3. Binary Cross-Entropy Loss  
   - Measures prediction error  
   - Includes clipping to avoid log(0) issues  

4. Logistic Regression Class (Scratch Implementation)  
   - Parameters initialized to zero  
   - Gradient descent updates for weights and bias  
   - Loss tracked across iterations  

5. Model Training & Evaluation  
   - Accuracy, precision, and recall computed on test data  

6. Visualizations  
   - Loss convergence curve  
   - Decision boundary plot  

---

📊 Results
Typical performance on the synthetic dataset:
- Accuracy: ~0.85–0.95  
- Precision: ~0.85–0.95  
- Recall: ~0.85–0.95  

The loss curve shows smooth convergence, and the decision boundary separates the two classes effectively.

---

📈 Visual Outputs
- Loss Convergence Plot: Shows how binary cross-entropy decreases over iterations.  
- Decision Boundary Plot: Illustrates how the model separates two classes in 2D space.  

---


