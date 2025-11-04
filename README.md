# Spam_Detection_using_LogisticRegression
# 📧 Spam Detection Using Machine Learning  

## 🧠 Overview  
This project is a **Spam Detection System** that classifies emails as **Spam** or **Ham (Not Spam)** using **Machine Learning** and **Natural Language Processing (NLP)** techniques.  
It applies **TF-IDF (Term Frequency–Inverse Document Frequency)** for text vectorization and **Logistic Regression** for binary classification.  

---

## 🎯 Objective  
The goal is to build an intelligent model that can automatically identify and filter out spam emails from legitimate messages.

---

## 📂 Dataset  
The dataset used is **`mail_data.csv`**, which contains the following columns:  

| Column | Description |
|:--------|:-------------|
| `Category` | Label indicating whether the message is “spam” or “ham” |
| `Message` | The actual text content of the email |

**Label Encoding:**  
- `spam` → 0  
- `ham` → 1  

---

## 🧰 Technologies Used  
- 🐍 **Python 3.x**  
- 📘 **NumPy**  
- 📗 **Pandas**  
- ⚙️ **Scikit-learn (sklearn)**  

---

## ⚙️ Installation & Setup  

### 1️⃣ Clone the Repository  
```bash
git clone https://github.com/your-username/spam-detection.git
cd spam-detection
```

## 2️⃣ Install Required Libraries
```
pip install numpy pandas scikit-learn
```

## 3️⃣ Add Dataset
Place your **mail_data.csv** file in the project directory.

## 4️⃣ Run the Project
```
python spam_detection.py
```

---

## 🧩 Workflow

- **Load Dataset** – Read the CSV file using Pandas and handle missing values.  
- **Preprocess Data** – Convert text labels (“spam” / “ham”) into numeric values (0 / 1).  
- **Split Data** – Divide data into 80% training and 20% testing sets using `train_test_split()`.  
- **Feature Extraction** – Transform text into numeric features using `TfidfVectorizer`.  
- **Model Training** – Train a `LogisticRegression` model on the training data.  
- **Model Evaluation** – Measure model accuracy using `accuracy_score`.  
- **Prediction** – Input a new email to test whether it’s spam or ham.

---

## 📊 Model Performance

| Metric         | Accuracy |
|----------------|-----------|
| Training Data  | ~96%      |
| Testing Data   | ~95%      |

---

## 🧾 Example Prediction
```python
input_your_mail = ["""Subject: Quick question about the project deadline
Hi Sarah,
Just checking in on the status of the quarterly report..."""]

input_data_features = feature_extraction.transform(input_your_mail)
prediction = model.predict(input_data_features)

if prediction == 0:
print("The mail is a SPAM mail")
else:
print("The mail is a HAM mail")
```

**Output:**

The mail is a HAM mail


---

## 📁 Project Structure

```
📦 spam-detection
│
├── mail_data.csv # Dataset file
├── spam_detection.py # Main source code
└── README.md # Project documentation

```

---

## 🚀 Future Enhancements

- 🧠 Integrate Deep Learning models like LSTM or BERT for higher accuracy.  
- 🌐 Build a web app using Flask or Streamlit.  
- 📊 Add visual analytics for spam vs ham distribution.  
- 📬 Connect to email APIs for real-time spam filtering.  

---

## 👨‍💻 Author

**SANTHOSE AROCKIARAJ J**  
📫 [santhoseajms@gmail.com](mailto:santhoseajms@gmail.com)  
🔗 [https://github.com/Santhose-DOC](https://github.com/Santhose-DOC)

---

## 🏁 Conclusion

This project demonstrates an effective and simple approach to **Email Spam Detection** using **Machine Learning** and **Natural Language Processing**.  
It provides a strong foundation for developing advanced, real-time AI-based email filtering systems.

---
