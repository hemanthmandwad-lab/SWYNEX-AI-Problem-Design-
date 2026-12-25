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
`dataset.csv` contains 50 synthetic (AI-written) English queries, 10 per label. It contains no real student data.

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
