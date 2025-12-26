class Person:
    def __init__(self, name, age, country):
        self.name = name
        self.age = age
        self.country = country
    def display_details(self):
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")
        print(f"Country: {self.country}")
        print("-" * 20)
person1 = Person("Mubashir", 22, "Pakistan")
person2 = Person("Atta", 22, "Pakistan")
person1.display_details()
person2.display_details()
Name: Mubashir
Age: 22
Country: Pakistan
--------------------
Name: Atta
Age: 22
Country: Pakistan
--------------------
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
    def area(self):
        return self.width * self.height
    def perimeter(self):
        return 2 * (self.width + self.height)
rect = Rectangle(5, 3)
print(f"Rectangle width: {rect.width}, height: {rect.height}")
print(f"Area: {rect.area()}")
print(f"Perimeter: {rect.perimeter()}")
Rectangle width: 5, height: 3
Area: 15
Perimeter: 16
class Vehicle:
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year
    def display_details(self):
        print(f"Make: {self.make}")
        print(f"Model: {self.model}")
        print(f"Year: {self.year}")
        print("-" * 20)
class Car(Vehicle):
    def __init__(self, make, model, year, num_doors):
        super().__init__(make, model, year)  # Call parent constructor
        self.num_doors = num_doors
    def display_details(self):
        super().display_details()  # Display base vehicle details
        print(f"Number of doors: {self.num_doors}")
        print("-" * 20)
vehicle1 = Vehicle("Toyota", "Corolla", 2020)
vehicle1.display_details()
car1 = Car("Honda", "Civic", 2022, 4)
car1.display_details()
Make: Toyota
Model: Corolla
Year: 2020
--------------------
Make: Honda
Model: Civic
Year: 2022
--------------------
Number of doors: 4
--------------------
class BankAccount:
    def __init__(self, account_number, balance=0):
        self.account_number = account_number
        self.balance = balance
    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print(f"Deposited ${amount}. New balance: ${self.balance}")
        else:
            print("Deposit amount must be positive.")
    def withdraw(self, amount):
        if amount <= 0:
            print("Withdrawal amount must be positive.")
        elif amount > self.balance:
            print("Insufficient funds!")
        else:
            self.balance -= amount
            print(f"Withdrew ${amount}. New balance: ${self.balance}")
    def display_account(self):
        print(f"Account Number: {self.account_number}")
        print(f"Balance: ${self.balance}")
        print("-" * 20)
account1 = BankAccount("001", 100)
account2 = BankAccount("002", 500)
account1.deposit(150)
account2.deposit(200)
account1.withdraw(50)
account2.withdraw(100)
account1.display_account()
account2.display_account()
Deposited $150. New balance: $250
Deposited $200. New balance: $700
Withdrew $50. New balance: $200
Withdrew $100. New balance: $600
Account Number: 001
Balance: $200
--------------------
Account Number: 002
Balance: $600
--------------------
import math
class Shape:
    def area(self):
        raise NotImplementedError("Subclasses must implement the area method")
class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return math.pi * self.radius ** 2
class Triangle(Shape):
    def __init__(self, base, height):
        self.base = base
        self.height = height
    def area(self):
        return 0.5 * self.base * self.height
circle = Circle(5)
print(f"Circle radius: {circle.radius}")
print(f"Circle area: {circle.area():.2f}")
triangle = Triangle(6, 4)
print(f"Triangle base: {triangle.base}, height: {triangle.height}")
print(f"Triangle area: {triangle.area():.2f}")
Circle radius: 5
Circle area: 78.54
Triangle base: 6, height: 4
Triangle area: 12.00
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary  # monthly salary
    def annual_salary(self):
        return self.salary * 12
    def display_details(self):
        print(f"Name: {self.name}")
        print(f"Monthly Salary: ${self.salary}")
        print(f"Annual Salary: ${self.annual_salary()}")
        print("-" * 20)
class Manager(Employee):
    def __init__(self, name, salary, department, bonus=0):
        super().__init__(name, salary)
        self.department = department
        self.bonus = bonus  # annual bonus
    def annual_salary(self):
        return super().annual_salary() + self.bonus
    def display_details(self):
        print(f"Name: {self.name}")
        print(f"Department: {self.department}")
        print(f"Monthly Salary: ${self.salary}")
        print(f"Annual Salary (with bonus): ${self.annual_salary()}")
        print("-" * 20)
manager1 = Manager("Mubashir", 5000, "HR", bonus=5000)
manager2 = Manager("Mubeen", 7000, "IT", bonus=10000)
manager1.display_details()
manager2.display_details()
Name: Mubashir
Department: HR
Monthly Salary: $5000
Annual Salary (with bonus): $65000
--------------------
Name: Mubeen
Department: IT
Monthly Salary: $7000
Annual Salary (with bonus): $94000
--------------------
class Book:
    def __init__(self, title, author, publication_year):
        self.title = title
        self.author = author
        self.publication_year = publication_year
    def display_details(self):
        print(f"Title: {self.title}")
        print(f"Author: {self.author}")
        print(f"Publication Year: {self.publication_year}")
        print("-" * 20)
class Ebook(Book):
    def __init__(self, title, author, publication_year, price):
        super().__init__(title, author, publication_year)
        self.price = price
    def display_details(self):
        super().display_details()
        print(f"Price: ${self.price:.2f}")
        print("-" * 20)
ebook1 = Ebook("Python Programming", "Mubashir", 2023, 29.99)
ebook1.display_details()
Title: Python Programming
Author: Mubashir
Publication Year: 2023
--------------------
Price: $29.99
--------------------
class Animal:
    def __init__(self, species, sound):
        self.species = species
        self.sound = sound
    def make_sound(self):
        print(f"The {self.species} says: {self.sound}")
class Dog(Animal):
    def __init__(self, species, sound, color):
        super().__init__(species, sound)
        self.color = color
    def make_sound(self):
        print(f"The {self.color} {self.species} says: {self.sound}")
dog1 = Dog("Dog", "Woof!", "brown")
dog1.make_sound()
The brown Dog says: Woof!
class Bank:
    def __init__(self, name):
        self.name = name
        self.branches = []
    def add_branch(self, branch_name):
        if branch_name not in self.branches:
            self.branches.append(branch_name)
            print(f"Branch '{branch_name}' added.")
        else:
            print(f"Branch '{branch_name}' already exists.")
    def remove_branch(self, branch_name):
        if branch_name in self.branches:
            self.branches.remove(branch_name)
            print(f"Branch '{branch_name}' removed.")
        else:
            print(f"Branch '{branch_name}' does not exist.")
    def display_branches(self):
        print(f"Branches of {self.name}:")
        if self.branches:
            for branch in self.branches:
                print(f"- {branch}")
        else:
            print("No branches available.")
        print("-" * 20)
my_bank = Bank("Meezan Bank")
my_bank.add_branch("Downtown")
my_bank.add_branch("Uptown")
my_bank.add_branch("Faisal Bank")
my_bank.display_branches()
my_bank.remove_branch("Uptown")
my_bank.display_branches()
Branch 'Downtown' added.
Branch 'Uptown' added.
Branch 'Faisal Bank' added.
Branches of Meezan Bank:
- Downtown
- Uptown
- Faisal Bank
--------------------
Branch 'Uptown' removed.
Branches of Meezan Bank:
- Downtown
- Faisal Bank
--------------------
class Product:
    def __init__(self, product_id, name, price):
        self.product_id = product_id
        self.name = name
        self.price = price  # Price per unit
    def total_price(self, quantity):
        return self.price * quantity
    def display_details(self):
        print(f"Product ID: {self.product_id}")
        print(f"Name: {self.name}")
        print(f"Price per unit: ${self.price:.2f}")
        print("-" * 20)
class PersonalCareProduct(Product):
    def __init__(self, product_id, name, price, warranty_period):
        super().__init__(product_id, name, price)
        self.warranty_period = warranty_period  # in months
    def total_price(self, quantity):
        base_total = super().total_price(quantity)
        warranty_cost = base_total * 0.05 * (self.warranty_period / 12)  # 5% per year
        return base_total + warranty_cost
    def display_details(self):
        super().display_details()
        print(f"Warranty Period: {self.warranty_period} months")
        print("-" * 20)
pc_product = PersonalCareProduct("00125", "Imran Ahmed", 30, 12)
pc_product.display_details()
quantity = 3
print(f"Total price for {quantity} units (including warranty): ${pc_product.total_price(quantity):.2f}")
Product ID: 00125
Name: Imran Ahmed
Price per unit: $30.00
--------------------
Warranty Period: 12 months
--------------------
Total price for 3 units (including warranty): $94.50
class BankAccount:
    def __init__(self, account_number, account_holder, balance=0):
        self.account_number = account_number
        self.account_holder = account_holder
        self.balance = balance
    def deposit(self, amount):
        if amount > 0:
            self.balance += amount
            print(f"{self.account_holder} deposited ${amount}. New balance: ${self.balance}")
        else:
            print("Deposit amount must be positive.")
    def withdraw(self, amount):
        if amount <= 0:
            print("Withdrawal amount must be positive.")
        elif amount > self.balance:
            print("Insufficient funds!")
        else:
            self.balance -= amount
            print(f"{self.account_holder} withdrew ${amount}. New balance: ${self.balance}")
    def transfer(self, amount, target_account):
        if amount <= 0:
            print("Transfer amount must be positive.")
        elif amount > self.balance:
            print("Insufficient funds to transfer!")
        else:
            self.balance -= amount
            target_account.balance += amount
            print(f"{self.account_holder} transferred ${amount} to {target_account.account_holder}.")
            print(f"{self.account_holder} balance: ${self.balance}")
            print(f"{target_account.account_holder} balance: ${target_account.balance}")
    def display_account(self):
        print(f"Account Number: {self.account_number}")
        print(f"Account Holder: {self.account_holder}")
        print(f"Balance: ${self.balance}")
        print("-" * 20)
account1 = BankAccount("001", "Mubashir", 1000)
account2 = BankAccount("002", "mubi", 500)
account3 = BankAccount("003", "Atta", 200)
account1.deposit(200)              # Alice deposits $200
account2.withdraw(100)             # Bob withdraws $100
account1.transfer(300, account3)   # Alice transfers $300 to Charlie
account1.display_account()
account2.display_account()
account3.display_account()
Mubashir deposited $200. New balance: $1200
mubi withdrew $100. New balance: $400
Mubashir transferred $300 to Atta.
Mubashir balance: $900
Atta balance: $500
Account Number: 001
Account Holder: Mubashir
Balance: $900
--------------------
Account Number: 002
Account Holder: mubi
Balance: $400
--------------------
Account Number: 003
Account Holder: Atta
Balance: $500
--------------------
class University:
    def __init__(self, name):
        self.name = name
        self.departments = []
    def add_department(self, department_name):
        if department_name not in self.departments:
            self.departments.append(department_name)
            print(f"Department '{department_name}' added.")
        else:
            print(f"Department '{department_name}' already exists.")
    def remove_department(self, department_name):
        if department_name in self.departments:
            self.departments.remove(department_name)
            print(f"Department '{department_name}' removed.")
        else:
            print(f"Department '{department_name}' does not exist.")
    def display_departments(self):
        print(f"Departments of {self.name}:")
        if self.departments:
            for dept in self.departments:
                print(f"- {dept}")
        else:
            print("No departments available.")
        print("-" * 20)
uni = University("Karachi University")
uni.add_department("Computer Science")
uni.add_department("Physics")
uni.add_department("Mathematics")
uni.display_departments()
uni.remove_department("Physics")
uni.display_departments()
Department 'Computer Science' added.
Department 'Physics' added.
Department 'Mathematics' added.
Departments of Karachi University:
- Computer Science
- Physics
- Mathematics
--------------------
Department 'Physics' removed.
Departments of Karachi University:
- Computer Science
- Mathematics
--------------------
