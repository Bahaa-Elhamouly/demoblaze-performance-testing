\# 🧪 Demoblaze Performance Testing Project

This project contains performance test scenarios for the \[Demoblaze](https://www.demoblaze.com/) website, created using \*\*Apache JMeter\*\*.  

It is designed to evaluate the response time, throughput, and stability of key user actions.

---

\## ⚙️ Tools \& Technologies

\- \*\*Apache JMeter 5.6.3\*\*

\- Java (required to run JMeter)

\- CSV/JTL result files

\- HTML report generation

---

\## 📁 Project Structure

demoblaze-performance-testing/

├── README.md

├── test-plans/

│ ├── homepage\_test.jmx

│ └── login\_test.jmx

├── results/

│ ├── homepage\_results.jtl

│ └── login\_results.jtl

├── reports/

│ ├── homepage\_report/

│ └── login\_report/

└── screenshots/

├── thread groups/

│ ├── homepage\_threadgroup.png

│ └── login\_threadgroup.png

├── http\_requests/

│ ├── homepage\_request.png

│ └── login\_request.png

├── results/

│ ├── homepage\_results.png

│ └── login\_results.png

└── reports/

├── homepage\_report.png

└── login\_report.png

---

\- `test-plans/` → JMeter test plan files (`.jmx`)

\- `results/` → Raw execution results (`.jtl`)

\- `reports/` → Generated HTML reports

\- `screenshots/` → Screenshots captured from test executions

---

\## 📝 Test Plan Details

\- \*\*Thread Groups\*\*:

&nbsp; - `TG\_HomePage`: Sends GET requests to the homepage (`/`)

&nbsp; - `TG\_Login`: Sends POST requests to `https://api.demoblaze.com/login`


\- \*\*HTTP Request Defaults\*\*:

&nbsp; - Configured with the base URL to avoid repetition


\- \*\*Listeners\*\*:

&nbsp; - View Results Tree (for debugging)

&nbsp; - Summary Report

&nbsp; - Simple Data Writer (saves results as `.jtl` in the `results/` folder)

---

\## 📊 Running the Tests

1\. Open JMeter

2\. Load the `.jmx` test plan from the `test-plans/` folder

3\. Run the test

4\. The results will be saved as `.jtl` files inside the `results/` folder

---

\## 📈 Generating HTML Reports

After running a test, you can generate a detailed HTML report from the `.jtl` file using the command line:

```bash

cd C:\\apache-jmeter-5.6.3\\bin


jmeter -g D:\\demoblaze\\results\\homepage\_results.jtl -o D:\\demoblaze\\reports\\homepage\_report


jmeter -g D:\\demoblaze\\results\\login\_results.jtl -o D:\\demoblaze\\reports\\login\_report

---

📸 Screenshots

* Thread Groups.
* HTTP Requests.
* Results.
* Reports.

---

📌 Notes

* You can add more scenarios (Thread Groups) for other user flows.
* You can also add an Aggregate Report listener inside JMeter for quick stats view.
* Always start testing with a low number of users (threads), then gradually increase.