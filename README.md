numbers=list(map(int,input("Enter numbers: ").split()))
numbers=sorted(set(numbers))
print("Second Largest:",numbers[-2])
Output
Enter numbers: 3 7 2 9 1
Second Largest: 7
