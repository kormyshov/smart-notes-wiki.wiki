```
def f(a):
    return sum(map(int, str(a)[:-3])) == sum(map(int, str(a)[-3:]))
 
n = int(input())
for i in range(n):
    a = int(input())
    print('Yes' if f(a + 1) or f(a - 1) else 'No')
```