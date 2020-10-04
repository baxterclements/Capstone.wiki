Prototype for basic password checker. This will be redone in C# in order to create a GUI. In addition to this the code will contain a basic dictionary attack checker. Below is placeholder code done in python. This should cover the basics.


```python
passwd = input("Please input a strong made up password \n")
number = 0
uppercase = 0
spec_char = 0


for letter in passwd:
    if letter.isdigit():
        number = number+1
    if letter.isupper():
        uppercase = uppercase+1
    if not letter.isalpha() and not letter.isdigit():
        spec_char = spec_char+1

print("\n")
print("Your password:")
print("is",len(passwd),"character(s) long")
print("has",number,"number(s) in it")
print("has",uppercase,"uppercase letter(s) in it")
print("has",spec_char,"special character(s) in it")

print("\n")
if number < 2 or uppercase < 2 or spec_char <1 or len(passwd) < 12:
    print("This password could use some work")
    if number < 2:
        print("Try adding some numbers to your password")
    if uppercase <2:
        print("Try adding some uppercase letters to your password")
    if spec_char <1:
        print("Try adding some special characters to your password")
    if len(passwd) <12:
        print("Try making your password longer")

if number >= 2 and uppercase >=2 and spec_char >=1 and len(passwd) >= 12:
    print("Your password is great!")
```



