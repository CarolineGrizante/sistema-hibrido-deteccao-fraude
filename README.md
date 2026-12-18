<h1 align="center">🛡️ Hybrid Fraud Detection System </h1>

<p align="center">
  This repository contains the code, methodologies, and results of an intelligent credit card fraud prevention system. The project combines the predictive power of Machine Learning (<strong>Random Forest</strong>) with the determinism of <strong>Business Heuristics</strong> and ethical compliance required by LGPD/GDPR through <strong>data anonymization</strong>.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

---

## Project Overview

The major challenge in traditional anti-fraud systems lies in severe class imbalance and the sophistication of modern attacks (Carding, Account Takeover, Brute-Force Attacks).

This project proposes a layered approach (**Defense in Depth**):
1. **Heuristic Layer:** Filters based on critical business rules (e.g., transaction velocity, successive authentication failures) that generate a preliminary risk score.
2. **Artificial Intelligence Layer:** A supervised model trained to learn complex behaviors and camouflaged patterns that bypass fixed rules.
3. **Data Privacy:** Masking and cryptographic hashing of sensitive data during the feature engineering stage.

<div align="center">
  <img src="DeteccaoFraudeIA/HashEn.jpeg" alt="Data anonymization via hashing" width="450">
</div>

---

## Experimental Methodology

The hybrid engine was subjected to a rigorous pipeline of **20 experimental scenarios** to test its resilience limits. Data was extracted and validated using the Kaggle environment. Experiments ranged from the ideal baseline scenario to "Absolute Chaos" (noise injection, removal of essential columns, and insertion of atypical/VIP customer profiles).

### Performance Evolution

The chart below consolidates metric behavior as test environment complexity increases:

<div align="center">
  <img src="DeteccaoFraudeIA/Evolucao.png" alt="Performance evolution chart" width="600">
</div>

The figure maps the behavior of the hybrid system under the most critical stress tests of the research. The phenomenon of **Algorithmic Resilience** is clearly observable: even under 'Chaos' and 'Noise' scenarios (Tests 11 and 12), where fake data was camouflaged within consolidated accounts, overall accuracy remained linear. The inflection point occurs in Test 14 (SMOTE), where indiscriminate synthetic data generation caused subtle class overlap, dropping Recall to its lowest level (**0.95**).

The definitive validation of the proposed approach is consolidated in Test 15 (ADASYN): by focusing learning on hard-to-detect transactions (decision boundary), the algorithm recovered maximum sensitivity of **1.0**, completely eliminating false negatives without destabilizing overall system accuracy.

While Overall Accuracy remained stable, **Recall (the Golden Metric)** fluctuated in a controlled manner under the highest-stress scenarios, demonstrating that the system does not collapse under corrupted data or coordinated attacks.

---

## The Balancing Challenge: SMOTE vs. ADASYN

One of the main focuses of this research was the statistical handling of class imbalance. Two of the most popular synthetic oversampling techniques were evaluated:

### 1. SMOTE
By balancing the dataset 50/50 uniformly, the decision boundary generated "neighborhood noise," causing the model to suffer its greatest sensitivity degradation, closing with a **Recall of 0.95**.

### 2. ADASYN
Unlike the previous method, ADASYN focused synthetic data generation specifically on the hardest transition zones (where frauds attempted to mimic VIP customer transactions). The result was full sensitivity recovery, achieving **1.0 (100%) Recall**.

The comparative impact of these techniques and stress scenarios can be seen in the ranking below:

<div align="center">
  <img src="DeteccaoFraudeIA/Hanking.png" alt="Comparative ranking" width="600">
</div>

---

## Confusion Matrices (Kaggle Validation)

The matrices extracted from the Kaggle environment visually validate the distribution of the model's predictions. The hybrid system ensured strict control over **False Positives** (avoiding blocking legitimate customers, as seen in the "VIP Paradox") while reducing False Negatives to zero during critical automated attacks.

![Nighttime transactions](DeteccaoFraudeIA/Teste1.png)
![Analyzing behavioral profile](DeteccaoFraudeIA/Teste2.png)
![Dirty data in the database](DeteccaoFraudeIA/Teste3.png)
![idade_conta_dias column neutralized](DeteccaoFraudeIA/Teste4.png)
![Oversampling with SMOTE](DeteccaoFraudeIA/Teste5.png)
![Oversampling with ADASYN](DeteccaoFraudeIA/Teste6.png)

---

## Technologies Used

- **Main Language:** Python 3.x
- **Data Manipulation & Statistics:** `pandas`, `numpy`
- **Machine Learning & Sampling:** `scikit-learn`, `imblearn` (SMOTE/ADASYN)
- **Data Visualization:** `matplotlib`, `seaborn`
- **Computing Environment:** Kaggle Notebooks

---

## Conclusion

The results demonstrated that fusing business heuristics with adaptive algorithmic intelligence creates a highly resilient system. The use of **ADASYN** proved to be the superior approach for handling complex financial fraud, keeping systems secure even under adverse conditions and in strict compliance with LGPD/GDPR.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
