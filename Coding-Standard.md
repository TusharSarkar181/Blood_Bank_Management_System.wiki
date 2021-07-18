# Coding Standards: (Python)
### Variable Name:<br>
Variable name should in lower case. For multiple word variables(avoid multiple words in all lowercase), they should be in **“lower_case_with_underscores”**.

**Example:**<br>
this_is_a_variable_name<br>
my_code<br>
for Boolean type variable start with “is/has/have”. (if it’s not necessary then you can use a general naming convention).<br>
Examples is_pass = True

### Constants Name:
Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Examples**<br>
MAX_NUMBER<br>
TOTAL<br>

### Method Name:
Method name should in lower case. For multiple word variables, the should be in **“lower_case_with_underscores”.**

**Example:**<br>
def my_function():<br>
….print("Hello from a function")<br>

### Class Name:<br>
Class names must be in camelcase.

**Example:**
class MyClass

### Exception Names:<br>
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).<br>

### Indentation:<br>
Use 4 spaces per indentation level. No tabs. Ever.<br>

**Example:**
if (this_is_one_thing and<br>
….that_is_another_thing):<br>
….do_something()

### Operators and assignments:
Always use spaces around operators and assignments <br>(a = 1).<br> The only exception is for function and method keyword arguments<br> (my_function(1, key='a')).

### Strings:
Use single quotes for strings. Double quotes must be reserved for docstrings and string blocks.<br>

**Example:**<br>
'This is a project.'

### Inline comments:
For inline comments, at least two spaces between the statement and the beginning of the comment <br>

**Example:**<br>
(a = 1­­  # This is a comment about a).