
"""
Library Management System - Python Project
Features:
  - Add / Remove Books
  - Issue / Return Books
  - View All Books
  - Search Books
  - Member Management
  - File-based persistence (JSON)
"""
 
import json
import os
from datetime import datetime, timedelta
 
# ─────────────────────────────────────────────
#  File paths
# ─────────────────────────────────────────────
BOOKS_FILE   = "books.json"
MEMBERS_FILE = "members.json"
ISSUED_FILE  = "issued_books.json"
 
 
# ─────────────────────────────────────────────
#  Helper – load / save JSON
# ─────────────────────────────────────────────
def load_data(filepath: str) -> dict | list:
    if os.path.exists(filepath):
        with open(filepath, "r") as f:
            return json.load(f)
    return {}
 
 
def save_data(filepath: str, data: dict | list) -> None:
    with open(filepath, "w") as f:
        json.dump(data, f, indent=4)
 
 
# ─────────────────────────────────────────────
#  Book Management
# ─────────────────────────────────────────────
def add_book() -> None:
    books = load_data(BOOKS_FILE)
 
    book_id    = input("Enter Book ID       : ").strip()
    title      = input("Enter Book Title    : ").strip()
    author     = input("Enter Author Name   : ").strip()
    category   = input("Enter Category      : ").strip()
    quantity   = int(input("Enter Quantity  : "))
 
    if book_id in books:
        print("⚠  Book ID already exists. Updating quantity.")
        books[book_id]["quantity"] += quantity
    else:
        books[book_id] = {
            "title"    : title,
            "author"   : author,
            "category" : category,
            "quantity" : quantity,
            "available": quantity,
        }
 
    save_data(BOOKS_FILE, books)
    print("✅  Book added successfully!\n")
 
 
def remove_book() -> None:
    books   = load_data(BOOKS_FILE)
    book_id = input("Enter Book ID to remove: ").strip()
 
    if book_id not in books:
        print("❌  Book not found.\n")
        return
 
    del books[book_id]
    save_data(BOOKS_FILE, books)
    print("✅  Book removed successfully!\n")
 
 
def view_all_books() -> None:
    books = load_data(BOOKS_FILE)
 
    if not books:
        print("📚  No books in the library yet.\n")
        return
 
    print("\n" + "=" * 75)
    print(f"{'ID':<10} {'Title':<25} {'Author':<20} {'Category':<12} {'Avail':>5}")
    print("=" * 75)
    for bid, info in books.items():
        print(
            f"{bid:<10} {info['title']:<25} {info['author']:<20} "
            f"{info['category']:<12} {info['available']:>5}"
        )
    print("=" * 75 + "\n")
 
 
def search_book() -> None:
    books   = load_data(BOOKS_FILE)
    keyword = input("Enter title or author to search: ").strip().lower()
 
    results = {
        bid: info
        for bid, info in books.items()
        if keyword in info["title"].lower() or keyword in info["author"].lower()
    }
 
    if not results:
        print("🔍  No matching books found.\n")
        return
 
    print("\n--- Search Results ---")
    for bid, info in results.items():
        print(
            f"ID: {bid}  |  {info['title']}  by  {info['author']}"
            f"  |  Available: {info['available']}"
        )
    print()
 
 
# ─────────────────────────────────────────────
#  Member Management
# ─────────────────────────────────────────────
def add_member() -> None:
    members   = load_data(MEMBERS_FILE)
    member_id = input("Enter Member ID  : ").strip()
    name      = input("Enter Name       : ").strip()
    email     = input("Enter Email      : ").strip()
    phone     = input("Enter Phone      : ").strip()
 
    if member_id in members:
        print("⚠  Member ID already exists.\n")
        return
 
    members[member_id] = {
        "name"  : name,
        "email" : email,
        "phone" : phone,
        "books_issued": [],
    }
    save_data(MEMBERS_FILE, members)
    print("✅  Member added successfully!\n")
 
 
def view_all_members() -> None:
    members = load_data(MEMBERS_FILE)
 
    if not members:
        print("👤  No members registered yet.\n")
        return
 
    print("\n" + "=" * 65)
    print(f"{'ID':<10} {'Name':<20} {'Email':<25} {'Phone':<15}")
    print("=" * 65)
    for mid, info in members.items():
        print(f"{mid:<10} {info['name']:<20} {info['email']:<25} {info['phone']:<15}")
    print("=" * 65 + "\n")
 
 
# ─────────────────────────────────────────────
#  Issue & Return
# ─────────────────────────────────────────────
def issue_book() -> None:
    books     = load_data(BOOKS_FILE)
    members   = load_data(MEMBERS_FILE)
    issued    = load_data(ISSUED_FILE)
 
    member_id = input("Enter Member ID : ").strip()
    book_id   = input("Enter Book ID   : ").strip()
 
    if member_id not in members:
        print("❌  Member not found.\n")
        return
 
    if book_id not in books:
        print("❌  Book not found.\n")
        return
 
    if books[book_id]["available"] <= 0:
        print("⚠  Sorry, no copies available right now.\n")
        return
 
    issue_key = f"{member_id}_{book_id}"
    if issue_key in issued:
        print("⚠  This member has already issued this book.\n")
        return
 
    issue_date  = datetime.now()
    return_date = issue_date + timedelta(days=14)
 
    issued[issue_key] = {
        "member_id"  : member_id,
        "book_id"    : book_id,
        "issue_date" : issue_date.strftime("%Y-%m-%d"),
        "return_date": return_date.strftime("%Y-%m-%d"),
        "fine"       : 0,
    }
 
    books[book_id]["available"] -= 1
    members[member_id]["books_issued"].append(book_id)
 
    save_data(BOOKS_FILE,   books)
    save_data(MEMBERS_FILE, members)
    save_data(ISSUED_FILE,  issued)
 
    print(
        f"✅  Book issued!\n"
        f"    Issue Date  : {issue_date.strftime('%Y-%m-%d')}\n"
        f"    Return By   : {return_date.strftime('%Y-%m-%d')}\n"
    )
 
 
def return_book() -> None:
    books     = load_data(BOOKS_FILE)
    members   = load_data(MEMBERS_FILE)
    issued    = load_data(ISSUED_FILE)
 
    member_id = input("Enter Member ID : ").strip()
    book_id   = input("Enter Book ID   : ").strip()
    issue_key = f"{member_id}_{book_id}"
 
    if issue_key not in issued:
        print("❌  No record of this book being issued to this member.\n")
        return
 
    record      = issued[issue_key]
    return_date = datetime.strptime(record["return_date"], "%Y-%m-%d")
    today       = datetime.now()
 
    fine = 0
    if today > return_date:
        overdue_days = (today - return_date).days
        fine         = overdue_days * 2          # ₹2 per day
        print(f"⚠  Overdue by {overdue_days} day(s).  Fine: ₹{fine}")
 
    books[book_id]["available"] += 1
    members[member_id]["books_issued"].remove(book_id)
    del issued[issue_key]
 
    save_data(BOOKS_FILE,   books)
    save_data(MEMBERS_FILE, members)
    save_data(ISSUED_FILE,  issued)
 
    print("✅  Book returned successfully!\n")
 
 
def view_issued_books() -> None:
    issued  = load_data(ISSUED_FILE)
    books   = load_data(BOOKS_FILE)
    members = load_data(MEMBERS_FILE)
 
    if not issued:
        print("📋  No books are currently issued.\n")
        return
 
    print("\n" + "=" * 80)
    print(f"{'Member':<15} {'Book':<25} {'Issued On':<12} {'Due Date':<12} {'Fine':>6}")
    print("=" * 80)
    today = datetime.now()
    for key, rec in issued.items():
        member_name = members.get(rec["member_id"], {}).get("name", rec["member_id"])
        book_title  = books.get(rec["book_id"],   {}).get("title",  rec["book_id"])
        due_date    = datetime.strptime(rec["return_date"], "%Y-%m-%d")
        fine        = max(0, (today - due_date).days) * 2 if today > due_date else 0
        print(
            f"{member_name:<15} {book_title:<25} "
            f"{rec['issue_date']:<12} {rec['return_date']:<12} {fine:>5}₹"
        )
    print("=" * 80 + "\n")
 
 
# ─────────────────────────────────────────────
#  Menus
# ─────────────────────────────────────────────
BOOK_MENU = """
──────────────────────────────
        📚 BOOK MENU
──────────────────────────────
  1. Add Book
  2. Remove Book
  3. View All Books
  4. Search Book
  0. Back
──────────────────────────────
"""
 
MEMBER_MENU = """
──────────────────────────────
       👤 MEMBER MENU
──────────────────────────────
  1. Add Member
  2. View All Members
  0. Back
──────────────────────────────
"""
 
ISSUE_MENU = """
──────────────────────────────
       🔄 ISSUE / RETURN
──────────────────────────────
  1. Issue Book
  2. Return Book
  3. View Issued Books
  0. Back
──────────────────────────────
"""
 
MAIN_MENU = """
══════════════════════════════
   📖 LIBRARY MANAGEMENT SYSTEM
══════════════════════════════
  1. Book Management
  2. Member Management
  3. Issue / Return Books
  0. Exit
══════════════════════════════
"""
 
 
def book_menu() -> None:
    while True:
        print(BOOK_MENU)
        choice = input("Enter choice: ").strip()
        if   choice == "1": add_book()
        elif choice == "2": remove_book()
        elif choice == "3": view_all_books()
        elif choice == "4": search_book()
        elif choice == "0": break
        else: print("⚠  Invalid choice.\n")
 
 
def member_menu() -> None:
    while True:
        print(MEMBER_MENU)
        choice = input("Enter choice: ").strip()
        if   choice == "1": add_member()
        elif choice == "2": view_all_members()
        elif choice == "0": break
        else: print("⚠  Invalid choice.\n")
 
 
def issue_menu() -> None:
    while True:
        print(ISSUE_MENU)
        choice = input("Enter choice: ").strip()
        if   choice == "1": issue_book()
        elif choice == "2": return_book()
        elif choice == "3": view_issued_books()
        elif choice == "0": break
        else: print("⚠  Invalid choice.\n")
 
 
# ─────────────────────────────────────────────
#  Entry Point
# ─────────────────────────────────────────────
def main() -> None:
    while True:
        print(MAIN_MENU)
        choice = input("Enter choice: ").strip()
        if   choice == "1": book_menu()
        elif choice == "2": member_menu()
        elif choice == "3": issue_menu()
        elif choice == "0":
            print("👋  Goodbye!\n")
            break
        else:
            print("⚠  Invalid choice.\n")
 
 
if __name__ == "__main__":
    main()
