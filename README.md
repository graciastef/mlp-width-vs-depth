# Width vs Depth in MLP (From Scratch)

This project investigates how **width** (number of neurons per layer) and **depth** (number of hidden layers) affect the behaviour and performance of a Multilayer Perceptron (MLP) on a classification task.

The focus is on understanding how architectural choices influence:

1. **Convergence speed** (training dynamics)
2. **Final performance** (training and test accuracy)
3. **Weight distribution and gradient behaviour**

---

## 📊 Dataset

The model is trained and evaluated on the **UCI Wine Dataset**, a 3-class classification dataset with:

- 178 samples  
- 13 numerical features  
- 3 wine categories  

This dataset is well-suited for controlled architectural experiments due to its moderate size and clear class separation.

---

## 🧠 Implementation

The MLP is implemented **entirely from scratch**, including:

- Parameter initialization  
- Forward propagation  
- Backward propagation  
- Manual gradient computation  
- Weight updates  

No high-level deep learning frameworks are used for training.  
This allows full inspection of:

- Weights at each layer  
- Gradients during backpropagation  
- Weight norms and distributions over time  

---

## 🔬 Experimental Design

Different architectures are compared by varying:

- **Width** → neurons per hidden layer  
- **Depth** → number of hidden layers  

All experiments use consistent:
- Data splits  
- Learning rate  
- Training procedure  

Metrics tracked:
- Training loss per epoch  
- Training accuracy  
- Test accuracy  
- Weight and gradient statistics  
