# ML NOTEBOOK - COMPLETE SUMMARY 

### 1. Main Ideas
- AI > ML > Deep Learning (circles inside each other)
- Algorithm = recipe, Model = result after fit
- Features (X) = clues, Label (y) = answer

### 2. The 3 Jobs - EXAM TABLE
| Question | Job | Supervised? | Model |
|---|---|---|---|
| Spam? Mango? Yes/No? | Classification | Yes | MultinomialNB, DecisionTree |
| What price? Litres? | Regression | Yes | LinearRegression |
| Find natural groups | Clustering | No | KMeans |

Fixed list = Classification. Number = Regression. No labels = Clustering.

### 3. 4 Steps Always
1. Get data pd.DataFrame
2. Split train_test_split (only supervised!)
3. Learn model.fit(X_train, y_train)
4. Predict model.predict(new_data)

Text: vectorizer.fit_transform(X_train) learns words, transform(X_test) only.

### 4. Key Code
- fit = learn
- transform = change with what learned
- fit_transform = both
- predict = answer
- predict_proba = how sure [0.01, 0.99]
- [['size_m2']] two brackets = table (need this!)
- random_state=42 = same result every run

### 5. Results
- Spam: "Win free money..." -> [spam]. Accuracy 1.0 but test only 6 emails.
- Loan: Rule loan_amount <= 275 -> repaid (1). Client 90 income, 150 loan -> [1] repaid.
- Houses: 85m2 -> 33.7M. Mistake 0.48M. 120m2 -> 46.6M, 45m2 -> 18.8M. Don't predict 500m2.
- Customers KMeans: No y! kmeans.fit(customers)
  2 groups: loses detail
  3 groups BEST: 10v/7k loyal small, 4.8v/21k regular, 1.8v/51k rare big
  4 groups: unnecessary split 56k/42k
  Group numbers 0,1,2 are random - read averages.
- Lotion: 28k spend -> 264 bottles. Regression.

### 6. Evaluation & Problems
- Why split? Check model really learned, not just remembered.
- Overfitting = memorizes training, fails new.
- Accuracy 1.0 not perfect if tiny test.
- Errors: ModuleNotFound -> !pip install, NameError -> run cells order, KeyError -> check column name, Expected 2D -> add brackets.

### 7. Ethics
- Model can be unfair if data unfair. Check who missing.
- People's data = private. Need permission, remove names.
