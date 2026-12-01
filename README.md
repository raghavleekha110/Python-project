# Python-project
Built a Personal Expense and Budget Analyzer
import csv
import os
from datetime import datetime

EXPENSES_FILE = "expenses.csv"
BUDGET_FILE = "budget.txt"
DEFAULT_BUDGET = 5000.0

CATEGORIES = [
    "Food",
    "Travel",
    "Academics",
    "Entertainment",
    "Bills",
    "Miscellaneous"
]


def setup_files():
    if not os.path.exists(EXPENSES_FILE):
        file = open(EXPENSES_FILE, "w", newline="")
        writer = csv.writer(file)
        writer.writerow(["Date", "Category", "Amount", "Description"])
        file.close()

    if not os.path.exists(BUDGET_FILE):
        file = open(BUDGET_FILE, "w")
        file.write(str(DEFAULT_BUDGET))
        file.close()


def get_budget():
    try:
        file = open(BUDGET_FILE, "r")
        data = file.read().strip()
        file.close()
        return float(data)
    except:
        return DEFAULT_BUDGET


def save_budget(new_amount):
    file = open(BUDGET_FILE, "w")
    file.write(str(round(new_amount, 2)))
    file.close()


def get_all_expenses():
    expenses = []
    if not os.path.exists(EXPENSES_FILE):
        return expenses

    file = open(EXPENSES_FILE, "r")
    reader = csv.reader(file)
    next(reader, None)

    for row in reader:
        if len(row) == 4:
            record = {
                "date": row[0],
                "category": row[1],
                "amount": float(row[2]),
                "description": row[3]
            }
            expenses.append(record)

    file.close()
    return expenses


def save_expense(date, category, amount, description):
    file = open(EXPENSES_FILE, "a", newline="")
    writer = csv.writer(file)
    writer.writerow([date, category, round(amount, 2), description])
    file.close()


def get_valid_amount(message):
    while True:
        user_input = input(message)
        try:
            amount = float(user_input)
            if amount > 0:
                return amount
            else:
                print("  -> Please enter an amount greater than 0.\n")
        except ValueError:
            print("  -> Invalid input! Please enter numbers only.\n")


def choose_category():
    print("\nChoose a Category:")
    for i in range(len(CATEGORIES)):
        print(f"  {i + 1}. {CATEGORIES[i]}")

    while True:
        choice = input("\nEnter category number (1-6): ")
        if choice.isdigit():
            index = int(choice) - 1
            if 0 <= index < len(CATEGORIES):
                return CATEGORIES[index]
        print("  -> Invalid choice! Pick a number between 1 and 6.")


def add_expense():
    print("\n" + "-" * 40)
    print(" ADD NEW EXPENSE")
    print("-" * 40)

    amount = get_valid_amount("Enter amount (INR): ")
    category = choose_category()

    description = input("\nEnter a short note/description: ").strip()
    if description == "":
        description = "No description"

    current_time = datetime.now().strftime("%Y-%m-%d %H:%M")
    save_expense(current_time, category, amount, description)

    print(f"\n[SUCCESS] Saved INR {amount:.2f} under '{category}'!")


def view_expenses():
    expenses = get_all_expenses()

    print("\n" + "-" * 40)
    print(" ALL RECORDED EXPENSES")
    print("-" * 40)

    if len(expenses) == 0:
        print("\nNo expenses recorded yet.")
        return

    for i in range(len(expenses)):
        item = expenses[i]
        print(f"\n{i + 1}. {item['category']} - INR {item['amount']:.2f}")
        print(f"   Date : {item['date']}")
        print(f"   Note : {item['description']}")

    print("\n" + "-" * 40)


def view_summary():
    expenses = get_all_expenses()
    budget = get_budget()

    print("\n" + "-" * 40)
    print(" MONTHLY BUDGET SUMMARY")
    print("-" * 40)

    if len(expenses) == 0:
        print("\nNo expenses found. Add an expense first to see the summary.")
        return

    total_spent = 0.0
    category_totals = {}
    for cat in CATEGORIES:
        category_totals[cat] = 0.0

    for item in expenses:
        total_spent = total_spent + item["amount"]
        cat = item["category"]
        category_totals[cat] = category_totals[cat] + item["amount"]

    remaining = budget - total_spent
    usage_percent = (total_spent / budget) * 100

    print(f"\nMonthly Budget    : INR {budget:.2f}")
    print(f"Total Spent       : INR {total_spent:.2f}")
    print(f"Remaining Balance : INR {remaining:.2f}")
    print(f"Budget Used       : {usage_percent:.1f}%")

    print("\nBudget Status:")
    if usage_percent >= 100:
        print(f"  [CRITICAL] You overspent by INR {abs(remaining):.2f}!")
    elif usage_percent >= 85:
        print("  [WARNING] You have used over 85% of your monthly budget.")
    elif usage_percent >= 50:
        print("  [MODERATE] You have crossed 50% of your budget. Spend carefully.")
    else:
        print("  [SAFE] Your spending is well within the limit.")

    print("\nSpending by Category:")
    highest_category = ""
    highest_amount = 0.0

    for cat in CATEGORIES:
        amt = category_totals[cat]
        percent = (amt / total_spent) * 100
        print(f"  - {cat:<14} : INR {amt:>8.2f}  ({percent:.1f}%)")

        if amt > highest_amount:
            highest_amount = amt
            highest_category = cat

    print(f"\nHighest Spending  : {highest_category} (INR {highest_amount:.2f})")
    print("-" * 40)


def update_budget():
    print("\n" + "-" * 40)
    print(" UPDATE MONTHLY BUDGET")
    print("-" * 40)

    current = get_budget()
    print(f"\nCurrent Monthly Budget: INR {current:.2f}")

    new_budget = get_valid_amount("Enter new monthly budget (INR): ")
    save_budget(new_budget)

    print(f"\n[SUCCESS] Monthly budget updated to INR {new_budget:.2f}!")


def main():
    setup_files()

    while True:
        print("\n========================================")
        print("        BUDGET EXPENSE TRACKER")
        print("========================================")
        print("  1. Add Daily Expense")
        print("  2. View All Expenses")
        print("  3. View Summary & Budget Alert")
        print("  4. Update Monthly Budget")
        print("  5. Exit")
        print("========================================")

        choice = input("\nSelect an option (1-5): ").strip()

        if choice == "1":
            add_expense()
        elif choice == "2":
            view_expenses()
        elif choice == "3":
            view_summary()
        elif choice == "4":
            update_budget()
        elif choice == "5":
            print("\nExiting Budget Expense Tracker. Goodbye!\n")
            break
        else:
            print("\n  -> Invalid option! Please enter a number from 1 to 5.")


main()
