# Python
Coding for Armstrong Number :

num = int(input("Enter a number: "))
n = num
p = len(str(num))
total = 0

while n>0:
    d=n%10
    total+= d**p
    n//=10

if total == num:
    print("Armstrong Number")
else:
    print("Not an Armstrong Number")
