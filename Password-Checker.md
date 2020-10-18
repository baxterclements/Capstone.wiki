## Demonstration Video
* [Video 1](https://drive.google.com/file/d/1YD0bxa20NBWBL7qUaFB532PbrX7N-2Fn/view?usp=sharing)
* [Video 2](https://drive.google.com/file/d/1X8szHNN_F-r8dbldRZXk8iTZ_cdlU4xS/view?usp=sharing)
* [Video 3](https://drive.google.com/file/d/1iFotClnItJvtBpnD-UoC0dySX8OhHgb4/view?usp=sharing)
# Python Code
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

# C# Code
Below here is the C# code that will be implemented into a GUI. This code is subject to change.

```C#
using System;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices;

namespace Password
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Please input a strong made up password \n");
            string passwd = Console.ReadLine();
            int number = 0;
            int upper = 0;
            int spec_char = 0;
            int rating = 0;
            bool dict = false;
            char[] passwd_char = passwd.ToCharArray();
            for (int i = 0; i < passwd_char.Length; i++)
            {
                char passwd_let = passwd_char[i];
                if (char.IsDigit(passwd_let))
                {
                    number++;
                }
                if (char.IsUpper(passwd_char[i]))
                {
                    upper++;
                }
                if (char.IsLetterOrDigit(passwd_char[i]) == false)
                {
                    spec_char++;
                }
            }
           
            if (upper >= 2)
            {
                Console.WriteLine("Your password has " +upper+" uppercase letter which is good");
                rating++;
            }
            else
            {
                Console.WriteLine("You should consider adding more uppercase letters to your password");
            }

            if (number >= 2)
            {
                Console.WriteLine("Your password has " + number + " uppercase letter which is good");
                rating++;
            }
            else
            {
                Console.WriteLine("You should consider adding more numbers to your password");
            }

            if (spec_char >=1)
            {
                Console.WriteLine("Your password has " + spec_char + " uppercase letter which is good");
                rating++;
            }
            else
            {
                Console.WriteLine("You should add a special character to your password");
            }

            if (passwd.Length >= 8)
            {
                Console.WriteLine("Your password meets the minimum length requirement of 8");
                rating++;
            }
            else
            {
                Console.WriteLine("Your password is too short it needs to be 8 or more characters long!");
            }

            if (rating == 4)
            {
                Console.WriteLine("Your password meets all of the basic requirements!");
            }
            else
            {
                Console.WriteLine("Your password does not meet all the minimum strength requirements");
            }
            Console.WriteLine("");
            Console.WriteLine("Now checking your password against a list of commonly used phrases");

            string line;
            StreamReader reader = File.OpenText("commonpass.txt");
            while ((line = reader.ReadLine()) != null)
            {
                if (reader.ReadLine().ToLower() == passwd.ToLower())
                {
                    Console.WriteLine("Your password matches a commonly used password. Please try using something else");
                    dict = true;
                    break;
                }
              
            }
            if (!dict)
            {
                Console.WriteLine("Your password is unique");
            }

            if (!dict && rating == 4)
            {
                Console.WriteLine("Your password has passed all of the strength tests well done!");
            }

        }
    }
}
```

