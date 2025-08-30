import sqlite3
from cryptography.fernet import Fernet
import os

# --- Load or Create Secret Key ---
if not os.path.exists("secret.key"):
    key = Fernet.generate_key()
    with open("secret.key", "wb") as key_file:
        key_file.write(key)

with open("secret.key", "rb") as key_file:
    key = key_file.read()

fernet = Fernet(key)

# --- Create Database ---
conn = sqlite3.connect("database.db")
cursor = conn.cursor()
cursor.execute("""
CREATE TABLE IF NOT EXISTS passwords (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    site TEXT NOT NULL,
    username TEXT NOT NULL,
    password TEXT NOT NULL
)
""")
conn.commit()


# --- Functions ---
def add_password(site, username, password):
    encrypted_pass = fernet.encrypt(password.encode())
    cursor.execute("INSERT INTO passwords (site, username, password) VALUES (?, ?, ?)", 
                   (site, username, encrypted_pass))
    conn.commit()
    print("✅ Password saved successfully!")


def view_passwords():
    cursor.execute("SELECT id, site, username, password FROM passwords")
    rows = cursor.fetchall()
    for row in rows:
        decrypted_pass = fernet.decrypt(row[3]).decode()
        print(f"[{row[0]}] {row[1]} | {row[2]} | {decrypted_pass}")


def delete_password(record_id):
    cursor.execute("DELETE FROM passwords WHERE id=?", (record_id,))
    conn.commit()
    print("🗑️ Deleted successfully!")


# --- CLI Menu ---
def menu():
    while True:
        print("\n🔐 Offline Password Manager")
        print("1. Add Password")
        print("2. View Passwords")
        print("3. Delete Password")
        print("4. Exit")

        choice = input("👉 Choose an option: ")

        if choice == "1":
            site = input("Enter Site Name: ")
            username = input("Enter Username: ")
            password = input("Enter Password: ")
            add_password(site, username, password)

        elif choice == "2":
            view_passwords()

        elif choice == "3":
            record_id = input("Enter Record ID to delete: ")
            delete_password(record_id)

        elif choice == "4":
            print("👋 Exiting...")
            break
        else:
            print("❌ Invalid choice, try again.")


if __name__ == "__main__":
    menu()
