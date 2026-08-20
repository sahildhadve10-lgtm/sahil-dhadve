# sahil-dhadve
# Smart Parking and Traffic Information System
# Google Colab Compatible

import sqlite3
import random

# ---------------- DATABASE ----------------

conn = sqlite3.connect("parking.db")
cursor = conn.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS parking(
    slot TEXT PRIMARY KEY,
    status TEXT
)
""")

cursor.execute("SELECT COUNT(*) FROM parking")
count = cursor.fetchone()[0]

if count == 0:
    slots = [
        ("A1", "Available"),
        ("A2", "Available"),
        ("A3", "Available"),
        ("B1", "Available"),
        ("B2", "Available"),
        ("B3", "Available"),
        ("C1", "Available"),
        ("C2", "Available")
    ]
    cursor.executemany("INSERT INTO parking VALUES (?, ?)", slots)
    conn.commit()


# ---------------- FUNCTIONS ----------------

def display_slots():
    print("\n===== PARKING STATUS =====")
    cursor.execute("SELECT * FROM parking")
    rows = cursor.fetchall()

    for slot, status in rows:
        print(f"{slot} : {status}")


def book_slot():
    slot = input("Enter Slot Number: ").upper()

    cursor.execute("SELECT status FROM parking WHERE slot=?", (slot,))
    row = cursor.fetchone()

    if row is None:
        print("Invalid Slot")
        return

    if row[0] == "Occupied":
        print("Slot Already Occupied")
    else:
        cursor.execute(
            "UPDATE parking SET status='Occupied' WHERE slot=?",
            (slot,)
        )
        conn.commit()
        print("Booking Successful")


def release_slot():
    slot = input("Enter Slot Number: ").upper()

    cursor.execute("SELECT status FROM parking WHERE slot=?", (slot,))
    row = cursor.fetchone()

    if row is None:
        print("Invalid Slot")
        return

    cursor.execute(
        "UPDATE parking SET status='Available' WHERE slot=?",
        (slot,)
    )

    conn.commit()
    print("Slot Released Successfully")


def traffic_info():

    traffic = {
        "MG Road": random.choice(["Low", "Medium", "High"]),
        "Station Road": random.choice(["Low", "Medium", "High"]),
        "Market Area": random.choice(["Low", "Medium", "High"]),
        "Highway": random.choice(["Low", "Medium", "High"])
    }

    print("\n===== TRAFFIC INFORMATION =====")

    for road, level in traffic.items():
        print(f"{road} : {level}")


# ---------------- MENU ----------------

while True:

    print("\n========== SMART PARKING ==========")
    print("1. View Parking Slots")
    print("2. Book Parking Slot")
    print("3. Release Parking Slot")
    print("4. View Traffic Information")
    print("5. Exit")

    choice = input("Enter Choice: ")

    if choice == "1":
        display_slots()

    elif choice == "2":
        book_slot()

    elif choice == "3":
        release_slot()

    elif choice == "4":
        traffic_info()

    elif choice == "5":
        print("Thank You")
        break

    else:
        print("Invalid Choice")
 
conn.close()
