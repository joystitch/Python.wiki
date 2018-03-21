- 1
```
print('There are %d punctuation marks.' %(count))
```
format_string %(argument_to_convert)

**Example:**
```
s1 = 'Hello, World!'
s2 = s1[:7] + 'Python!'
j = 0
for i in s2[:]:
    if i in [',','!','?','.']:
        j += 1
print(s2)
print('There are %d punctuation marks.' %(j))
```

- 2
```
print('There are {0:d} punctuation marks.'.format(count))  #{0:d}其中数字表示参数对应的序号，d是格式说明符
```
format_string.format(argument_to_convert)  

**Example:** 
```
s1 = 'Hello, World!'
s2 = s1[:7] + 'Python!'
j = 0
for i in s2[:]:
    if i in [',','!','?','.']:
        j += 1
print(s2)
print('There are {0:d} punctuation marks.'.format(j))
```