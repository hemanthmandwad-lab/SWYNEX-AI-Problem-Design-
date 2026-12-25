# SWYNEX Task 1: AI Problem Design

## Student Query Classifier

## 1. Problem
College offices receive many student messages. Staff read each one and forward it to the right department, which is slow. The goal is to classify each message automatically.

**Task type:** single-label text classification

| Label | Covers |
|---|---|
| Fees | payments, receipts, refunds, scholarships |
| Exams | timetable, hall ticket, results, revaluation |
| Admission | applications, documents, eligibility |
| Hostel | rooms, mess, hostel facilities |
| Other | anything else |

**Input:** "I paid my fees but did not get the receipt."
**Output:** Fees

## 2. User
- **Primary:** college helpdesk staff who route student queries.
- **Secondary:** students, who get faster replies.
- **Human role:** staff can correct any wrong label.

## 3. Data source
The appendix below contains 50 synthetic (AI-written) English queries, 10 per label. It contains no real student data.

- Development set: 30 rows (6 per label), for writing rules or prompt examples.
- Test set: 20 rows (4 per label), used only for the final evaluation.

## 4. Constraints
- **Scope:** English only, one label per message, no automatic replies.
- **Privacy:** remove names, phone numbers and roll numbers before processing real messages.
- **Cost:** must run on a normal laptop or a free tier.
- **Speed:** under 3 seconds per message.
- **Safety:** unclear or urgent messages go to a human.
- **Limitations:** the dataset is small and synthetic, so results may not reflect real messages.

## 5. Proposed approach
1. **Baseline:** keyword rules (for example, "receipt" means Fees).
2. **Model:** TF-IDF with Logistic Regression, trained on the development set.
3. **Comparison:** keep the model only if it beats the baseline.

## 6. Evaluation
| Metric | Target | Reason |
|---|---|---|
| Accuracy | at least 80% (16 of 20) | overall correctness |
| Macro F1 | at least 0.75 | treats every label equally |
| Confusion matrix | review | shows which labels get mixed up |
| Response time | under 3 s | usable by staff |

These are targets, not measured results. Every wrong prediction will be reviewed to find its cause.

## 7. Next steps
Build the baseline, train the model, evaluate on the test set and record the errors.

## Appendix: Sample dataset

| # | Query | Label | Split |
|---|---|---|---|
| 1 | I paid my fees but did not get the receipt | Fees | dev |
| 2 | What is the last date to pay the semester fee | Fees | dev |
| 3 | Money was deducted twice during fee payment | Fees | dev |
| 4 | Can I pay my tuition fee in installments | Fees | dev |
| 5 | How do I apply for a fee refund | Fees | dev |
| 6 | When will my scholarship amount be credited | Fees | dev |
| 7 | Is there a fine for late fee payment | Fees | test |
| 8 | The fee payment page is not opening | Fees | test |
| 9 | I need a fee structure for second year | Fees | test |
| 10 | My fee status still shows pending | Fees | test |
| 11 | When will the exam timetable be released | Exams | dev |
| 12 | I have not received my hall ticket | Exams | dev |
| 13 | How can I apply for revaluation | Exams | dev |
| 14 | My result shows absent but I wrote the paper | Exams | dev |
| 15 | What is the passing mark for internal exams | Exams | dev |
| 16 | My name is wrong on the hall ticket | Exams | dev |
| 17 | When are the backlog exams | Exams | test |
| 18 | Where is my exam center | Exams | test |
| 19 | When will semester results be declared | Exams | test |
| 20 | Can I get a photocopy of my answer sheet | Exams | test |
| 21 | How do I apply for direct second year admission | Admission | dev |
| 22 | What documents are needed for admission | Admission | dev |
| 23 | What is the eligibility for the computer branch | Admission | dev |
| 24 | Has the second merit list been published | Admission | dev |
| 25 | Can I change my branch after admission | Admission | dev |
| 26 | Is the admission form available online | Admission | dev |
| 27 | How do I cancel my admission | Admission | test |
| 28 | What was last year's cutoff | Admission | test |
| 29 | Can I submit my caste certificate later | Admission | test |
| 30 | When does the admission round close | Admission | test |
| 31 | How can I apply for a hostel room | Hostel | dev |
| 32 | The water supply in my hostel is not working | Hostel | dev |
| 33 | The mess food quality is poor | Hostel | dev |
| 34 | I want to change my hostel room | Hostel | dev |
| 35 | What time does the hostel gate close | Hostel | dev |
| 36 | The fan in room is broken | Hostel | dev |
| 37 | Is there wifi in the girls hostel | Hostel | test |
| 38 | Are parents allowed to visit the hostel | Hostel | test |
| 39 | The hostel bathroom needs cleaning | Hostel | test |
| 40 | Is a single room available in the hostel | Hostel | test |
| 41 | What are the library timings | Other | dev |
| 42 | How do I get a bonafide certificate | Other | dev |
| 43 | When is the annual cultural fest | Other | dev |
| 44 | I lost my ID card | Other | dev |
| 45 | Is there a bus facility from the city | Other | dev |
| 46 | How can I join the sports team | Other | dev |
| 47 | When does the placement training start | Other | test |
| 48 | Who is the contact for the NSS unit | Other | test |
| 49 | The classroom projector is not working | Other | test |
| 50 | Is the college open on Saturday | Other | test |
