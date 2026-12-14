# w2-4

```python
N = round(float(input()) * 100)

print(f"NOTAS:")

for i in [10000, 5000, 2000, 1000, 500, 200]:
    print(f"{N // i} nota(s) de R$ {i // 100}.00")
    N = N % i

print(f"MOEDAS:")

for i in [100, 50, 25, 10, 5, 1]:
    print(f"{N // i} moeda(s) de R$ {i / 100:.2f}")//注意/得到的全是浮点数
    N = N % i
```

