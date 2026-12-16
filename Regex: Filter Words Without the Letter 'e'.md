# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="671" height="540" alt="image" src="https://github.com/user-attachments/assets/e7eefda9-1a60-45e9-b31d-e89b20d71543" />

## Output
<img width="512" height="182" alt="image" src="https://github.com/user-attachments/assets/a8291f51-991f-4e46-9188-dbeb0207d13b" />


## Result
The program checks each word in ['goal', 'new', 'user', 'sit', 'eat', 'dinner'] using re.search(r"e", i) and collects only the words that do not contain 'e' (['goal', 'sit']) into l1.
