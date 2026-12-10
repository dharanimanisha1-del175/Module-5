# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```python
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def getName(self):
        return self.name

    def getAge(self):
        return self.age


class Employee(Details):
    def __init__(self, name, age, employee_id, department):
        super().__init__(name, age)
        self.employee_id = employee_id
        self.department = department

    def getEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print("Name:", self.getName())
        print("Age:", self.getAge())
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


# Input for Employee
print("Enter Employee Details:")
e_name = input("Name: ")
e_age = int(input("Age: "))
e_id = input("Employee ID: ")
e_dept = input("Department: ")

emp = Employee(e_name, e_age, e_id, e_dept)

# Input for Patient
print("\nEnter Patient Details:")
p_name = input("Name: ")
p_age = int(input("Age: "))
p_id = input("Patient ID: ")
p_disease = input("Disease: ")

pat = Patient(p_name, p_age, p_id, p_disease)

# Display Details
emp.getEmployeeDetails()
pat.getPatientDetails()
```
## Sample Output
```text
Enter Employee Details:
Name: Dharani
Age: 28
Employee ID: EMP101
Department: Cyber Security

Enter Patient Details:
Name: Arun
Age: 35
Patient ID: PAT205
Disease: Fever

--- Employee Details ---
Name: Dharani
Age: 28
Employee ID: EMP101
Department: Cyber Security

--- Patient Details ---
Name: Arun
Age: 35
Patient ID: PAT205
Disease: Fever
```
**## Result**
Thus, the Python program to demonstrate Hierarchical Inheritance using the base class Details and derived classes Employee and Patient was executed successfully.
