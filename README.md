# Future-Earth-2050-Simulator
Future Earth – 2050 Simulator

# Project: Future Earth - 2050 Simulator
# Created for GitHub

print("=" * 45)
print("       FUTURE EARTH - YEAR 2050")
print("=" * 45)

earth = {
    "Trees": 100,
    "Water": 100,
    "Clean Air": 100,
    "Technology": 50
}

print("\nWelcome to Future Earth!")
print("You are responsible for saving our planet.")

print("\nChoose your action:")
print("1. Plant Trees")
print("2. Save Water")
print("3. Reduce Pollution")
print("4. Develop Technology")
print("5. View Earth Status")

while True:
    choice = input("\nEnter your choice (1-5 or 0 to exit): ")

    if choice == "1":
        earth["Trees"] += 10
        earth["Clean Air"] += 5
        print(" You planted trees!")

    elif choice == "2":
        earth["Water"] += 10
        print("Water resources improved!")

    elif choice == "3":
        earth["Clean Air"] += 10
        print(" Pollution reduced!")

    elif choice == "4":
        earth["Technology"] += 10
        print("Technology developed!")

    elif choice == "5":
        print("\n----- EARTH STATUS -----")
        for resource, value in earth.items():
            print(f"{resource}: {min(value, 100)}%")

    elif choice == "0":
        print("\nThank you for protecting Earth!")
        break

    else:
        print("Invalid choice! Try again.")

print("\nYour actions can change the future!")
