# Data

The data comes from the Kaggle competition [Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk/data).
It is not in this repository: Kaggle's rules do not allow sharing it, and it is large (about 2.5 GB unzipped).

## How to download

1. Sign in to Kaggle and open the [competition rules](https://www.kaggle.com/competitions/home-credit-default-risk/rules). Click **I Understand and Accept** (needed once, also for late downloads).
2. On the [Data page](https://www.kaggle.com/competitions/home-credit-default-risk/data), click **Download All** (a zip file of about 690 MB).
3. Unzip it into this `data/` folder.

When it is done, this folder should contain:

| File | Rows | What it is |
|---|---|---|
| `application_train.csv` | 307,511 | The main table: one row per loan application, with the target (`TARGET` = 1: payment difficulties) |
| `application_test.csv` | 48,744 | The same without the target, for Kaggle submissions |
| `bureau.csv` | 1.7 million | The applicant's earlier loans at other banks (from the credit bureau) |
| `bureau_balance.csv` | 27 million | Month-by-month status of those bureau loans |
| `previous_application.csv` | 1.7 million | The applicant's earlier applications at Home Credit |
| `POS_CASH_balance.csv` | 10 million | Monthly balances of earlier point-of-sale and cash loans |
| `credit_card_balance.csv` | 3.8 million | Monthly balances of earlier credit cards |
| `installments_payments.csv` | 13.6 million | Every earlier instalment: when it was due, when and how much was paid |
| `HomeCredit_columns_description.csv` | | What every column means |
| `sample_submission.csv` | | The format of a Kaggle submission |

## How the tables connect

```
application_train / application_test      (SK_ID_CURR = the applicant)
├── bureau                                (SK_ID_CURR → SK_ID_BUREAU)
│   └── bureau_balance                    (SK_ID_BUREAU)
└── previous_application                  (SK_ID_CURR → SK_ID_PREV)
    ├── POS_CASH_balance                  (SK_ID_PREV)
    ├── credit_card_balance               (SK_ID_PREV)
    └── installments_payments             (SK_ID_PREV)
```

The model needs **one row per applicant**, so every other table must be summarised per `SK_ID_CURR` first
(for example: number of earlier loans, largest overdue amount, share of instalments paid late).
That is the main skill this project practises.
