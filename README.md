# RU-QA-SaeedGhani: Roman Urdu Question–Answer Dataset  
**Version:** 1.0  
**Language:** Roman Urdu  
**Domain:** Saeed Ghani Products (Skin Care, Hair Care, Herbal Items)  
**Pairs:** 116,000+ (Example structure shown below)

---

## 📌 Overview  
**RU-QA-SaeedGhani** is a large-scale **Roman Urdu Question–Answer (QA) dataset** created for training chatbots, RAG systems, and LLM fine-tuning related to **Saeed Ghani product information**.  
 
The dataset contains **question–answer pairs** where:  
- Questions are written in natural Roman Urdu (user-style queries).  
- Answers include product descriptions, benefits, usage instructions, and links to official product pages.  
- Content is domain-specific and adapted for customer support, FAQs, and generative models.

---

## 📂 Dataset Format  
Your dataset is stored in **JSON format** as a list of objects:

```json
[
  {
    "question": "Ye Anti Aging Glycerin water rose bhai Facial Toner kis tarah skin ke liye faidemand hai ...?",
    "answer": "Ye toner bohot hi behtareen ingredients ka mix hai jo skin ko hydrate karta hai..."
  },
  {
    "question": "Bataiye, Ye Anti Aging Glycerin plz water rose Facial Toner kis tarah skin ke liye faidemand hai ??",
    "answer": "Ye toner bohot hi behtareen ingredients ka mix hai jo skin ko hydrate karta hai..."
  }
]
