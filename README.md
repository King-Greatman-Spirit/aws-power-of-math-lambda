# ☁️ AWS Power of Math — Lambda + DynamoDB + Web UI

A hands-on **AWS serverless tutorial project**: a web page (`index.html`) that
sends numbers to an **API Gateway → Lambda** function (`PowerOfMathFunction`),
which computes the power, stores the result in **DynamoDB** (`PowerOfMathDatabase`),
and replies to the browser.

## 📂 Files

| File | Description |
|---|---|
| `index.html` | The web UI (client) — calls the API |
| `PowerOfMathFunction - Lambda-FINAL.txt` | Completed Lambda code (rename to `.py` to deploy) |
| `PowerOfMathFunction - Lambda-ORIGINAL.txt` | Tutorial starter version |
| `index-ORIGINAL.html` | Tutorial starter UI |

## 🛠 Deploy Outline

1. Create DynamoDB table `PowerOfMathDatabase` (partition key `ID`).
2. Create a Lambda function, paste the FINAL code, add DynamoDB permissions via an execution role (`Execution Role Policy JSON.txt` is a reference).
3. Put the Lambda behind API Gateway and point `index.html` at the API URL.

## 👤 Author

**King Greatman Spirit** — [github.com/King-Greatman-Spirit](https://github.com/King-Greatman-Spirit)
