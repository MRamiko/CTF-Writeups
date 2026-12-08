# Perceptron Train XOR

**Platform:** CyLab  
**Category:** Artificial intelligence  
**Challenge ID:** cl-002  
**Relevant tools:** Interactive perceptron training interface

## Objective and observations

The XOR truth table assigns opposite labels to diagonally adjacent points. A single linear decision boundary cannot perfectly separate those classes.

## Methodology

Plot the four binary input pairs mentally or on paper. The perceptron computes a weighted sum plus bias, then thresholds the result. Training adjusts weights, but no line separates both diagonals simultaneously. The exercise targets 75% accuracy, which corresponds to classifying three of the four examples correctly.

## Result and lessons

The training target illustrates a representational limit, not a training failure that can be repaired solely by tuning the learning rate.

## Defensive considerations

Choose a model with an appropriate hypothesis class. Nonlinear features or hidden layers can represent XOR; evaluation should include all truth-table cases.

## References

- [Public challenge explanation](https://daaaay.tistory.com/258?category=1392254)
- [CyLab Security Academy](https://learn.cylabacademy.org/)

---

*Documentation note: This challenge is recorded as previously completed in my account inventory. This write-up was reconstructed with AI-assisted research from the cited material, not from contemporaneous personal notes. The methodology describes the documented approach, not a verified record of my exact original steps; no new solve was performed for this write-up.*
