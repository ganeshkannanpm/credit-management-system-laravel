# 💳 Credit Management System — Laravel

A simple **Credit Management System** built with **Laravel**, **MySQL**, and **Tailwind CSS** (Bootstrap modal for payment form). Demonstrates authentication, business logic, and payment allocation (oldest bill first).

---

## ✨ Features

✅ User Authentication (Login with seeded users)
✅ Static Bill Data (seeded)
✅ Dashboard showing:

* Bill Number
* Total Bill Amount
* Paid Amount
* Pending Amount
* Payment Status
  ✅ Payment Modal to make payments
  ✅ Automatic payment allocation logic (oldest first)
  ✅ Status auto-update ("Payment Completed" when fully paid)
  ✅ Dashboard refresh after payment

---

## ⚙️ Tech Stack

| Layer    | Technology                           |
| -------- | ------------------------------------ |
| Backend  | Laravel 10+                          |
| Frontend | Tailwind CSS                         |
| Database | MySQL                                |
| Auth     | Custom Auth                          |

---

## 🧭 Usage Instructions

1. Login using seeded credentials.
2. View your **bills dashboard**.
3. Click **Pay Invoice** → enter date & amount.
4. System auto-allocates payment to oldest bills first.
5. Dashboard updates showing new amounts & statuses.

---

## 💡 Payment Allocation Logic

1. Fetch all pending bills (`amount > paid_amount`) ordered by **oldest first**.
2. Distribute entered payment across them sequentially.
3. Fully pay oldest first, partially pay next if needed.
4. Update `paid_amount` and `status` accordingly.
5. Save each bill’s payment entry in `payments` table.

### Example:

| Bill     | Total | Paid Before | Payment       | Result                    |
| -------- | ----- | ----------- | ------------- | ------------------------- |
| BILL-001 | ₹1200 | ₹0          | ₹1000         | Paid ₹1000 → Pending ₹200 |
| BILL-002 | ₹850  | ₹0          | ₹1000 (after) | Paid ₹800 → Pending ₹50   |

---