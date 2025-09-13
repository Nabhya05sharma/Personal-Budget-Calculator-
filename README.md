# Personal Budget Calculator

def budget_calculator():
    print("=== Personal Budget Calculator ===\n")

    # Get monthly income
    income = float(input("Enter your monthly income: ₹"))

    expenses = {}
    total_expenses = 0

    # Add expenses
    while True:
        category = input("\nEnter expense category (e.g., Rent, Food, Travel) or 'done' to finish: ")
        if category.lower() == "done":
            break

        amount = float(input(f"Enter amount for {category}: ₹"))
        expenses[category] = expenses.get(category, 0) + amount
        total_expenses += amount

    # Summary
    print("\n--- Budget Summary ---")
    print(f"Total Income: ₹{income:.2f}")
    print(f"Total Expenses: ₹{total_expenses:.2f}")

    print("\nExpenses Breakdown:")
    for category, amount in expenses.items():
        print(f"  {category}: ₹{amount:.2f}")

    savings = income - total_expenses
    if savings >= 0:
        print(f"\n✅ You saved ₹{savings:.2f} this month.")
    else:
        print(f"\n⚠️ You overspent by ₹{-savings:.2f} this month!")

# Run program
budget_calculator()
