* global - keyword to make the variable x belong to the global scope.

# data types
* str
* int
* float
* list [] or list((a,b,c))
* tuple ()  or tuple((a,b,c))
* dict {}
* set or set((a,b,c))
* bool
* NO CHAR TYPE only str

# data type convertion
* (int), (float), (complex)

# Features
* ther is no ";" in the end of a line
* # comments ''' ''' for multiline
* Python works with references if you use a = b (not a copy like in R)
* take first element of an array:   arrayName[0]
* take 2,3,4 elements    arrayName[1:4]  (left included, right not included)
* placeholders and format
```Python
myorder = "I want to pay {2} dollars for {0} pieces of item {1}."
print(myorder.format(quantity, itemno, price))
```
* "%in%" R = just "in" Python
* use "+" for concatanation
* in if use or\and instead of ||/&&
* add to list:   list_name.append("orange")
* add to set: set_name.add("orange")
* insert into a list: list_name.insert(index,"value")
* delete from a list or set: list_name.remove("value")
* for set also set_name.discard("value") (discard rises no error)
* get the last element in a list: list_name[-1]
* method to add multiple items (more_fruits) to the fruits set: fruits.update(more_fruits)
* dictionary car.get("key_name")
* set dictionary value: car["key"] = new_value
* delete from dictionary: car.pop("key") 
* delete all: car.clear()
* if a > b: pass   elif a < b:  pass else: return a+b
* while works with else block also
* for (x in list):
* for (x in range(n)):
* create function: def my_function()
* def my_function(*kids):     if you don't know how many params
* def my_function(**kid):     if you don't know the number of keyword arg.
* lambda functions: 
```Python
x = lambda a, b, c : a + b + c
print(x(5, 6, 2))
```
* class MyClass:
* new_object = MyClass()
* Private methods: __private_method_name__(arguments):
* Incheritance in Python:   class Student(Person):  
* import myModule as md   ---> from mymodule import person1
* print all functions in a module:    dir(mymodule)
* 


# Useful comands
* len(x)
* txt.strip() delete leading and trailing whitespace
* txt.upper()
* txt.replace(what,with_what)
* txt.split()
* rindex() / rfind()
* splitlines()
* isinstance()
* Search in string:
```Python
txt = "The rain in"
x = "ain" in txt
```
* type()
* Random: 
```Python
import random
print(random.randrange(1, 10))
```

```Python
f = open("demofile.txt", "r")
for x in f:
  print(x)
```

