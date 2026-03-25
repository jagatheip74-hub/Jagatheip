def calculate_grade(avg):
    if avg >= 90:
        return "A"
    elif avg >= 75:
        return "B"
    elif avg >= 60:
        return "C"
    else:
        return "Fail"

def main():
    print("🎓 Student Grade Calculator\n")

    name = input("Enter student name: ")

    marks = []
    for i in range(1, 4):
        m = float(input(f"Enter marks for subject {i}: "))
        marks.append(m)

    total = sum(marks)
    avg = total / len(marks)
    grade = calculate_grade(avg)

    print("\n📊 Result")
    print("Name:", name)
    print("Total Marks:", total)
    print("Average:", round(avg, 2))
    print("Grade:", grade)

main()
