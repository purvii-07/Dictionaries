# Dictionaries

#Program to loop thorugh each key and value
person = {'name':'Alice', 'age':10}
print("Preson Info:")
for k, v in person.items():
    print(f" {k} -> {v}")

#Program to combine into one dictionary and print it
d1, d2 = {'a':1}, {'b':2}
combined = {**d1, **d2}
print("Combined Dict:", combined)

#Program to change age to 11 in dict and print
person_info = {'name':'Bob', 'age':10}
person_info['age'] = 11
print("Updated info:",person_info)
