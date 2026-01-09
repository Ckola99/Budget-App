# Budget Tracker App

## Overview

A **Python-based budget tracking application** that helps manage finances across different spending categories. The app tracks deposits, withdrawals, and transfers between categories, and generates visual spending charts to analyze budget allocation. Built with object-oriented programming principles, this project demonstrates practical financial management tools.

---

## Features

- 💰 **Multiple Categories**: Create and manage different budget categories (Food, Clothing, Entertainment, etc.)
- 📥 **Deposits**: Add funds to any category with optional descriptions
- 📤 **Withdrawals**: Track spending with fund availability checks
- 🔄 **Transfers**: Move funds between categories with automatic tracking
- 💵 **Balance Tracking**: Real-time balance calculation for each category
- 📊 **Visual Charts**: Generate percentage-based spending charts
- 📝 **Transaction History**: Complete ledger of all financial activities

---

## Quick Start

```python
from budget import Category, create_spend_chart

# Create budget categories
food = Category('Food')
clothing = Category('Clothing')
auto = Category('Auto')

# Add initial deposits
food.deposit(1000, 'initial deposit')
clothing.deposit(500, 'initial deposit')
auto.deposit(300, 'initial deposit')

# Make some withdrawals
food.withdraw(10.15, 'groceries')
food.withdraw(15.89, 'restaurant')
clothing.withdraw(50, 'new shirt')
auto.withdraw(100, 'gas')

# Transfer between categories
food.transfer(50, clothing)

# View category details
print(food)

# Generate spending chart
print(create_spend_chart([food, clothing, auto]))
```

---

## The `Category` Class

### Constructor

```python
Category(name)
```

Creates a new budget category with the specified name.

**Parameters:**
- `name` (str): The name of the category

**Example:**
```python
food = Category('Food')
entertainment = Category('Entertainment')
```

---

### Instance Attributes

#### `name`
The category's name as a string.

#### `ledger`
A list containing all transaction records. Each transaction is a dictionary with:
- `amount` (float): The transaction amount (positive for deposits, negative for withdrawals)
- `description` (str): Optional description of the transaction

**Example ledger entry:**
```python
{'amount': 50.00, 'description': 'groceries'}
```

---

### Methods

#### `deposit(amount, description="")`

Adds funds to the category.

**Parameters:**
- `amount` (float): The amount to deposit
- `description` (str, optional): Description of the deposit (defaults to empty string)

**Returns:** None

**Example:**
```python
food.deposit(100, 'weekly budget')
food.deposit(50)  # No description
```

---

#### `withdraw(amount, description="")`

Withdraws funds from the category if sufficient balance exists.

**Parameters:**
- `amount` (float): The amount to withdraw
- `description` (str, optional): Description of the withdrawal (defaults to empty string)

**Returns:**
- `True` if withdrawal succeeded
- `False` if insufficient funds

**Example:**
```python
success = food.withdraw(25.50, 'lunch')
if success:
    print('Withdrawal successful')
else:
    print('Insufficient funds')
```

---

#### `get_balance()`

Calculates and returns the current balance of the category.

**Returns:** float - The current balance

**Example:**
```python
balance = food.get_balance()
print(f'Current balance: ${balance:.2f}')
```

---

#### `transfer(amount, category)`

Transfers funds from this category to another category.

**Parameters:**
- `amount` (float): The amount to transfer
- `category` (Category): The destination category object

**Returns:**
- `True` if transfer succeeded
- `False` if insufficient funds

**Behavior:**
- Withdraws from source with description `"Transfer to [Destination]"`
- Deposits to destination with description `"Transfer from [Source]"`

**Example:**
```python
food = Category('Food')
entertainment = Category('Entertainment')
food.deposit(100)

# Transfer $30 from Food to Entertainment
if food.transfer(30, entertainment):
    print('Transfer successful')
```

---

#### `check_funds(amount)`

Checks if the category has sufficient funds for a transaction.

**Parameters:**
- `amount` (float): The amount to check

**Returns:**
- `True` if funds are available
- `False` if insufficient

**Example:**
```python
if food.check_funds(50):
    print('Can afford this purchase')
```

---

#### `__str__()`

Returns a formatted string representation of the category for printing.

**Format:**
- Title line: 30 characters with category name centered between asterisks
- Transaction lines: Description (23 chars, left-aligned) + Amount (7 chars, right-aligned, 2 decimals)
- Total line: `Total: [balance]`

**Example:**
```python
food = Category('Food')
food.deposit(1000, 'deposit')
food.withdraw(10.15, 'groceries')
food.withdraw(15.89, 'restaurant and more food for dessert')
print(food)
```

**Output:**
```
*************Food*************
deposit                1000.00
groceries               -10.15
restaurant and more foo -15.89
Total: 973.96
```

---

## The `create_spend_chart()` Function

```python
create_spend_chart(categories)
```

Generates a bar chart showing the percentage of total spending by category.

**Parameters:**
- `categories` (list): A list of Category objects to include in the chart

**Returns:** str - A formatted bar chart string

**Chart Details:**
- **Title**: "Percentage spent by category"
- **Y-axis**: 0 to 100 in steps of 10
- **Bars**: Made with `o` characters
- **Percentages**: Based on withdrawals only (not deposits)
- **Rounding**: Percentages rounded down to nearest 10
- **Category names**: Written vertically below bars

**Example:**
```python
food = Category('Food')
clothing = Category('Clothing')
auto = Category('Auto')

food.deposit(1000)
food.withdraw(105.55)  # 10.5% of total spent

clothing.deposit(500)
clothing.withdraw(25.55)  # 2.5% of total spent

auto.deposit(300)
auto.withdraw(100)  # 10% of total spent

print(create_spend_chart([food, clothing, auto]))
```

**Output:**
```
Percentage spent by category
100|          
 90|          
 80|          
 70|          
 60|          
 50|          
 40|          
 30|          
 20|          
 10| o     o  
  0| o  o  o  
    ----------
     F  C  A  
     o  l  u  
     o  o  t  
     d  t  o  
        h     
        i     
        n     
        g     
```

---

## Complete Usage Example

```python
# Create categories
food = Category('Food')
clothing = Category('Clothing')
entertainment = Category('Entertainment')

# Initial deposits
food.deposit(1000, 'initial budget')
clothing.deposit(500, 'monthly allowance')
entertainment.deposit(200, 'fun money')

# Track spending
food.withdraw(100, 'groceries')
food.withdraw(50, 'restaurant')
clothing.withdraw(75, 'new jeans')
entertainment.withdraw(25, 'movie tickets')

# Transfer between categories
food.transfer(30, entertainment)

# Check balances
print(f'Food balance: ${food.get_balance():.2f}')
print(f'Clothing balance: ${clothing.get_balance():.2f}')
print(f'Entertainment balance: ${entertainment.get_balance():.2f}')

# View detailed category report
print('\n' + '='*50)
print(food)

# Generate spending chart
print('\n' + '='*50)
print(create_spend_chart([food, clothing, entertainment]))
```

---

## How It Works

### Transaction Tracking

Every financial operation (deposit, withdrawal, transfer) is recorded in the category's ledger:

```python
# Ledger structure
[
    {'amount': 1000.00, 'description': 'initial deposit'},
    {'amount': -10.15, 'description': 'groceries'},
    {'amount': -50.00, 'description': 'Transfer to Clothing'}
]
```

### Balance Calculation

The balance is calculated by summing all amounts in the ledger:

```python
balance = sum(item['amount'] for item in ledger)
```

### Transfer Mechanism

Transfers create two ledger entries:
1. Withdrawal from source category
2. Deposit to destination category

```python
# Transfer $50 from Food to Clothing
food.transfer(50, clothing)

# Food ledger: {'amount': -50, 'description': 'Transfer to Clothing'}
# Clothing ledger: {'amount': 50, 'description': 'Transfer from Food'}
```

### Spending Chart Algorithm

1. **Calculate withdrawals**: Sum all negative amounts per category
2. **Calculate percentages**: `(category_spent / total_spent) * 100`
3. **Round down**: Round to nearest 10 (e.g., 47% → 40%)
4. **Generate bars**: Place `o` at percentage levels
5. **Add labels**: Write category names vertically

---

## Testing

### Test Case 1: Basic Operations

```python
def test_basic_operations():
    food = Category('Food')
    food.deposit(1000, 'deposit')
    food.withdraw(10.15, 'groceries')
    food.withdraw(15.89, 'restaurant')
    
    assert food.get_balance() == 973.96
    assert len(food.ledger) == 3
```

### Test Case 2: Insufficient Funds

```python
def test_insufficient_funds():
    clothing = Category('Clothing')
    clothing.deposit(100)
    
    # Should fail
    result = clothing.withdraw(200, 'expensive jacket')
    assert result == False
    assert clothing.get_balance() == 100
```

### Test Case 3: Transfer

```python
def test_transfer():
    food = Category('Food')
    entertainment = Category('Entertainment')
    
    food.deposit(100)
    entertainment.deposit(50)
    
    # Transfer $30 from food to entertainment
    result = food.transfer(30, entertainment)
    
    assert result == True
    assert food.get_balance() == 70
    assert entertainment.get_balance() == 80
```

### Test Case 4: String Representation

```python
def test_string_format():
    food = Category('Food')
    food.deposit(1000, 'initial deposit')
    food.withdraw(10.15, 'groceries')
    
    output = str(food)
    
    assert '*************Food*************' in output
    assert 'Total: 989.85' in output
```

### Test Case 5: Spending Chart

```python
def test_spend_chart():
    food = Category('Food')
    clothing = Category('Clothing')
    
    food.deposit(1000)
    food.withdraw(100)
    clothing.deposit(500)
    clothing.withdraw(50)
    
    chart = create_spend_chart([food, clothing])
    
    assert 'Percentage spent by category' in chart
    assert 'Food' in chart
    assert 'Clothing' in chart
```

---

## Common Use Cases

### Personal Budget Management

```python
# Monthly budget allocation
salary = 3000

rent = Category('Rent')
groceries = Category('Groceries')
utilities = Category('Utilities')
savings = Category('Savings')

rent.deposit(salary * 0.30, 'monthly salary')
groceries.deposit(salary * 0.20, 'monthly salary')
utilities.deposit(salary * 0.10, 'monthly salary')
savings.deposit(salary * 0.40, 'monthly salary')
```

### Expense Tracking

```python
# Track daily expenses
daily = Category('Daily Expenses')
daily.deposit(100, 'daily budget')

daily.withdraw(5.50, 'coffee')
daily.withdraw(12.00, 'lunch')
daily.withdraw(3.00, 'parking')

print(f'Remaining: ${daily.get_balance():.2f}')
```

### Budget Reallocation

```python
# Move unused budget
necessities = Category('Necessities')
luxuries = Category('Luxuries')

necessities.deposit(500)
luxuries.deposit(100)

# Didn't spend much on necessities, move to luxuries
if necessities.get_balance() > 300:
    necessities.transfer(200, luxuries)
```

---

## Design Decisions

### Why Use Ledger Lists?

The ledger maintains a complete transaction history, allowing:
- Audit trails for all transactions
- Balance recalculation at any time
- Transaction reversal implementation
- Detailed reporting capabilities

### Why Store Negative Amounts?

Storing withdrawals as negative numbers:
- Simplifies balance calculation (just sum all amounts)
- Makes the ledger more intuitive
- Allows easy filtering of deposits vs. withdrawals

### Why Check Funds Separately?

The `check_funds()` method:
- Prevents duplicate validation code
- Ensures consistent fund checking
- Makes the code more maintainable
- Follows DRY (Don't Repeat Yourself) principle

---

## Error Handling

The app handles common error scenarios:

| Scenario | Behavior |
|----------|----------|
| Insufficient funds for withdrawal | Returns `False`, no withdrawal occurs |
| Insufficient funds for transfer | Returns `False`, no transfer occurs |
| Empty description | Defaults to empty string |
| Division by zero in chart | Chart handles 0 total spending |

---

## Formatting Details

### Category Print Format

```
*************Food*************   ← 30 chars total, centered name
groceries               -10.15   ← 23 chars desc, 7 chars amount
restaurant and more foo -15.89   ← Long descriptions truncated
Total: 973.96                    ← Always shows 2 decimals
```

### Chart Format

```
Percentage spent by category     ← Title
100|                             ← Y-axis labels (3 chars + |)
 90|                             ← Right-aligned percentages
    ----------                   ← 4 spaces + dashes
     F  C  A                     ← 5 spaces + vertical names
     o  l  u                     ← Each char followed by 2 spaces
```

---

## Future Enhancements

Potential improvements for the project:

- [ ] Add date/time stamps to transactions
- [ ] Implement transaction editing/deletion
- [ ] Add budget limits with alerts
- [ ] Create monthly/yearly summaries
- [ ] Export data to CSV/JSON
- [ ] Add income tracking
- [ ] Implement recurring transactions
- [ ] Create pie charts for spending
- [ ] Add multi-currency support
- [ ] Build a web interface
- [ ] Add transaction categories/tags
- [ ] Implement data persistence (database)

---

## Installation

### Requirements
- Python 3.6 or higher
- No external dependencies

### Setup

1. **Clone or download the repository**

2. **Save the code** to `budget.py`

3. **Run the example**:
```bash
python budget.py
```

---

## Project Structure

```
.
├── README.md
└── budget.py
    ├── Category class
    │   ├── __init__()
    │   ├── deposit()
    │   ├── withdraw()
    │   ├── get_balance()
    │   ├── transfer()
    │   ├── check_funds()
    │   └── __str__()
    └── create_spend_chart()
```

---

## Best Practices Demonstrated

- ✅ **Object-Oriented Design**: Clean class structure with encapsulation
- ✅ **Immutable Operations**: Methods don't modify external state
- ✅ **Defensive Programming**: Fund checking before transactions
- ✅ **Clear Naming**: Self-documenting method and variable names
- ✅ **Single Responsibility**: Each method has one clear purpose
- ✅ **DRY Principle**: `check_funds()` reused by multiple methods
- ✅ **User-Friendly Output**: Well-formatted strings and charts

---

## Learning Outcomes

This project teaches:

- 📚 Object-oriented programming in Python
- 💡 List and dictionary manipulation
- 🔢 Financial calculations and rounding
- 📊 Data visualization with ASCII art
- 🎯 Method design and reusability
- ✍️ String formatting and alignment
- 🧪 Software testing principles
- 🏗️ Project organization

---

## Contributing

Contributions welcome! Areas for improvement:

1. Add comprehensive unit tests
2. Implement data persistence
3. Create additional chart types
4. Add input validation
5. Build a CLI interface
6. Add documentation strings
7. Implement budget goals/limits
8. Create transaction filters

---

## License

This project is provided for educational purposes. No license restrictions are applied.

---

## Author

Created as a Python programming exercise to demonstrate object-oriented design and financial tracking concepts.

---

## Acknowledgments

Built as part of a programming challenge to practice:
- Class design and implementation
- Financial application development
- Data visualization techniques
- String formatting and manipulation
- Testing and validation strategies

---

## FAQ

### Q: Can I have negative deposits?
A: Yes, the code allows it, but it's not recommended for accurate tracking.

### Q: What happens if I transfer more than I have?
A: The transfer returns `False` and no transaction occurs.

### Q: Can categories have the same name?
A: Yes, but it may cause confusion in reports.

### Q: How precise are the calculations?
A: Amounts are stored as floats with 2 decimal place formatting.

### Q: Can I modify past transactions?
A: Not directly, but you can add correcting transactions.

---

## Support

For questions or issues:
- Review the code examples
- Check the test cases
- Examine the method documentation
- Open an issue on the repository

---

## Version History

### Version 1.0.0
- Initial release
- Category class with full transaction support
- Spending chart visualization
- Transfer functionality
- Balance tracking
- Formatted output

---

## Real-World Applications

This budget tracker can be adapted for:

- 💳 Personal finance management
- 🏢 Small business accounting
- 👨‍👩‍👧‍👦 Family budget planning
- 🎓 Student expense tracking
- 🏠 Household budget allocation
- 💼 Freelancer income/expense tracking
- 🎯 Savings goal monitoring
- 📊 Financial reporting
