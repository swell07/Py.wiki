# # py中的variables不需要指明，直接assign
input和print

input function
`name = input('What is your name? ')
color = input('What is your favorite color? ')
print(name + ' likes ' + color)`

`birth = int(input('Birth year: ')) #因为变量type没有指明，所以可能会造成不一致，所以input前需要定义类别,否则为str
age = 2021 - birth
print(age)`