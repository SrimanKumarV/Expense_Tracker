# Understanding JWT Authentication in Your Expense Tracker

This guide explains what JSON Web Tokens (JWT) are, how they secure your application, how to test them, and how your backend knows which user an expense belongs to.

## 1. What is JWT Auth and How Does It Work?

**JWT (JSON Web Token)** is an open standard used to securely transmit information between parties as a JSON object. In your application, it acts like a digital ID card.

### The Flow:
1. **Login:** When a user logs in with their email and password, the server verifies them. 
2. **Token Creation:** If the credentials are correct, the server creates a unique string (the JWT). Inside this string, the server "embeds" the user's unique Database ID (`user._id`). It then "signs" this token using the `JWT_SECRET` from your `.env` file so nobody can tamper with it.
3. **Token Handover:** The server sends this token back to the user (which you saw in your Talend API Tester response).
4. **Subsequent Requests:** Whenever the user wants to do something private (like view their dashboard or add an expense), they must show this "ID card" by attaching the token to their request headers.

### How it Ensures Security
* **Tamper-Proof:** Because the token is mathematically signed using your `JWT_SECRET`, if a hacker tries to modify the token (e.g., trying to change the ID to another user's ID), the signature becomes invalid and your server will immediately reject it with a `401 Unauthorized` error.
* **Stateless:** The server doesn't need to keep a list of active sessions in its memory. It just looks at the signature on the token.

---

## 2. How are Expenses Linked to the Logged-In User?

When you add an expense, you don't send the `userId` in your JSON body. So, how does the backend know who the expense belongs to?

It happens in two steps in your backend:

**Step 1: The `project` Middleware**
Before your request reaches the `addExpense` function, it passes through a middleware called `project` (in `middleware/authMiddleware.js`). 
This middleware:
1. Grabs the token from the request headers.
2. Verifies it using the `JWT_SECRET`.
3. Extracts the user's ID from the token payload.
4. Looks up the user in the database and **attaches the user object directly to the request** as `req.user`.

**Step 2: The `addExpense` Controller**
In `controllers/expenseController.js`, the very first line of `addExpense` is:
```javascript
const userId = req.user.id;
```
It grabs the ID from the `req.user` object that the middleware just attached. Then, when it creates the new expense in MongoDB, it saves that `userId` alongside the amount and category:
```javascript
const newExpense = new Expense({
    userId, // <-- This is what links the expense to the specific user!
    icon,
    category,
    amount,
    date: new Date(date),
});
```

---

## 3. How to Test Authenticated Routes in Talend API Tester

Now that you have your token from the `/login` route, here is how you use it to add an expense.

### Step 1: Copy your Token
From your successful `/login` response, copy the long string value of `"token"`. *(Do not copy the quotes, just the characters).*

### Step 2: Set up the Add Expense Request
1. **Method:** `POST`
2. **URL:** `http://localhost:5000/api/v1/expense/add`

### Step 3: Add the Authorization Header
This is the most critical step. You must pass the token in the Headers.
1. Go to the **Headers** section.
2. Click **Add header**.
3. **Name:** `Authorization`
4. **Value:** `Bearer YOUR_TOKEN_HERE` 
*(Replace `YOUR_TOKEN_HERE` with the token you copied. Note that there MUST be a space between the word `Bearer` and the token).*

### Step 4: Add the Body
1. Go to the **Body** section.
2. Select **Text** or **JSON**.
3. Paste the following data:
```json
{
  "icon": "🍔",
  "category": "Food",
  "amount": 25,
  "date": "2026-06-25"
}
```
*(Make sure you still have the `Content-Type: application/json` header set!)*

### Step 5: Send
Click **Send**. Because you provided the valid `Authorization` header, the `project` middleware will let you through, extract your user ID, and link this new $25 Food expense directly to your account in MongoDB!
