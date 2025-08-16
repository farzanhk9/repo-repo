import os
import json
import datetime
from collections import defaultdict

DATA_FILE = "habits.json"

def load_data():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    return {}

def save_data(data):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(data, f, indent=4)

def add_habit(data):
    habit = input("Enter a new habit to track: ")
    if habit in data:
        print("⚠️ Habit already exists.")
    else:
        data[habit] = {}
        save_data(data)
        print(f"✅ Habit '{habit}' added!")

def mark_done(data):
    if not data:
        print("📭 No habits to track yet.")
        return
    today = str(datetime.date.today())
    print("\nYour habits:")
    for i, habit in enumerate(data.keys(), start=1):
        print(f"{i}. {habit}")
    choice = input("Enter habit number you completed today: ")
    try:
        habit_name = list(data.keys())[int(choice)-1]
        data[habit_name][today] = True
        save_data(data)
        print(f"🎯 Marked '{habit_name}' as done today!")
    except:
        print("⚠️ Invalid choice.")

def view_summary(data):
    if not data:
        print("📭 No habits recorded yet.")
        return
    print("\n📊 Weekly Habit Summary:")
    last_7 = [str(datetime.date.today() - datetime.timedelta(days=i)) for i in range(6, -1, -1)]
    for habit, records in data.items():
        print(f"\nHabit: {habit}")
        for day in last_7:
            status = "✅" if records.get(day) else "❌"
            print(f"{day}: {status}")

def menu():
    data = load_data()
    while True:
        print("\n==== SMART DAILY HABIT TRACKER ====")
        print("1. Add a new habit")
        print("2. Mark habit as done today")
        print("3. View weekly summary")
        print("4. Exit")
        choice = input("Choose an option: ")
        if choice == "1":
            add_habit(data)
        elif choice == "2":
            mark_done(data)
        elif choice == "3":
            view_summary(data)
        elif choice == "4":
            break
        else:
            print("⚠️ Invalid choice. Try again.")

menu()

