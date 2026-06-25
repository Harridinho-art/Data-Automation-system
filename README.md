# Data-Automation-system
# ⚡ Data Entry Automation System

This repository demonstrates a general-purpose data automation system designed to eliminate the need for manual, mindless data entry. The core objective of this project is simple: take unorganized, raw source information from any medium and programmatically structure it into clean, organized Microsoft Excel files. 

*Note: To keep the core mechanics secure, the underlying Python scripts are kept in a private directory. This repository serves as the public log of the inputs, the execution environment, and the final outputs.*

---

## 🛠️ How the System Works: The 70/30 Reality Check

This system is built on a practical **70/30 framework** because no automated parser or extraction tool is 100% perfect on the first pass. Messy layouts, unexpected syntax, and unique handwriting variations will always throw edge cases at code. 

* **70% Scripted Automation:** The automated pipeline handles the bulk of the heavy lifting. It ingests the raw source data, extracts the relevant lines or text tokens, and builds the initial multi-tab Excel spreadsheet from scratch. I put 70% because judging from the content it generated for me from the sources I used, I'd say it was able to extract and automate 70% of the content.
* **30% Quality Control & Review:** The remaining 30% of the relevant information taken from the generated output would have to be to verified by me, this would include handling layout formatting tweaks, and fixing any minor parsing errors and whatnot. 

By automating the first 70%, hours of manual typing are reduced to just a few minutes of quick validation and quality control.

---

## 📸 The Execution Environment

Here is a look at the system compiling the data streams natively. The terminal processes the inputs and builds the destination workbooks directly in the local workspace directory.

####  VS Code & Workspace Files
 <img width="1906" height="1012" alt="Screenshot 2026-06-25 152225" src="https://github.com/user-attachments/assets/69228622-3c05-4f46-8910-8ff21a2c8e33" />
 <img width="1570" height="993" alt="Screenshot 2026-06-25 130634" src="https://github.com/user-attachments/assets/7f956b52-2108-4012-8f1d-ff055ee23e02" />
 <img width="1902" height="1013" alt="Screenshot 2026-06-24 201035" src="https://github.com/user-attachments/assets/ac289069-c926-4cbd-b3ec-068e6c65b3b1" />
 <img width="1850" height="936" alt="Screenshot 2026-06-24 194558" src="https://github.com/user-attachments/assets/c697d92f-9777-458f-9d4c-64aae07dc5f7" />
  

---

## 📂 Test Case 1: 3rd-Year University Finance Memos
The first test case involved processing dense, typed academic memos. The system had to read complex financial lines—including dividend growth models, capital expenditure matrices, and multi-period structures—and isolate the formulas and rules into separate, dedicated sheets without breaking the file architecture.

#### 📥 Raw Materials: Lecturer Memos/PDFs

[ [BRAECO LTD SOLUTIONS ---2025 EXAM.pdf](https://github.com/user-attachments/files/29342004/BRAECO.LTD.SOLUTIONS.---2025.EXAM.pdf)
[SWAN LTD SOLUTIONS-2025 EXAM.pdf](https://github.com/user-attachments/files/29341993/SWAN.LTD.SOLUTIONS-2025.EXAM.pdf)
 ]

#### 📤 Final Spreadsheet Output
* 👉 **View the final output ledger here:** [(https://github.com/user-attachments/files/29342020/Automated_Exam_Memos_Dashboard.xlsx)
](Automated_Exam_Memos_Dashboard.xlsx)

---

## 📂 Test Case 2: Handwritten High School Memos
The second test case moved completely away from typed text to stress-test the system against human handwriting. Using Grade 8 Economic and Management Sciences (EMS) exam memos, the system had to interpret messy red-ink handwriting, handle variable multiple-choice tokens, and reconstruct structured accounting columns like Cash Receipts Journals (CRJ) and Accounting Equations.

#### 📥 Raw Materials: Handwritten Exam Pages

 <img width="1118" height="1599" alt="IMG-20260625-WA0006" src="https://github.com/user-attachments/assets/9a902ea5-bc90-4746-bf57-eba8e871108c" />
 <img width="1196" height="1599" alt="IMG-20260625-WA0007" src="https://github.com/user-attachments/assets/9a4d6a79-b624-43a8-bbbf-5d94c609dd97" />
  <img width="1510" height="1600" alt="IMG-20260625-WA0008" src="https://github.com/user-attachments/assets/85896bea-9935-48a4-84d4-9ce8074daa44" />
  <img width="1117" height="1600" alt="IMG-20260625-WA0005" src="https://github.com/user-attachments/assets/3b508ffc-fc34-452d-824e-ba7a36d6a35f" />
     

#### 📤 Final Spreadsheet Output
* 👉 **View the final output ledger here:** {[(https://github.com/user-attachments/files/29342038/EMS_Grade8_Memos_Dashboard.xlsx)
](EMS_Grade8_Memos_Dashboard.xlsx)

---

## 💡 The Practical Benefit of Data Automation

Manually copying text, numbers, or scanned documents into spreadsheets wastes time and causes human error. This pipeline proves that any form of data entry can be automated to save time, whether you are:
* Transforming chaotic text logs or multi-page PDFs into organized data sets.
* Migrating raw, unstructured data streams directly into functional workspace ledgers.
* Accelerating reporting workflows by letting code do the drafting while you handle the final review.
