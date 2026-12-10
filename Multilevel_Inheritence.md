# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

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
## Result
Thus, the Python program to demonstrate Hierarchical Inheritance using the base class Details and derived classes Employee and Patient was executed successfully.
