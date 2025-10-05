def display_menu():
    print("\n----- Contact Book -----")
    print("1. Add Contact")
    print("2. View Contacts")
    print("3. Search Contact")
    print("4. Delete Contact")
    print("5. Update Contact")
    print("6. Exit")

contacts = {}

def add_contact():
    name = input("Enter contact name: ").strip()
    if name in contacts:
        print("Contact already exists.")
    else:
        phone = input("Enter phone number: ").strip()
        email = input("Enter email address: ").strip()
        contacts[name] = {'phone': phone, 'email': email}
        print(f"Contact '{name}' added.")

def view_contacts():
    if not contacts:
        print("No contacts to display.")
        return
    print("\n--- All Contacts ---")
    for name, info in contacts.items():
        print(f"Name: {name}, Phone: {info['phone']}, Email: {info['email']}")

def search_contact():
    name = input("Enter name to search: ").strip()
    if name in contacts:
        info = contacts[name]
        print(f"Found: {name} -> Phone: {info['phone']}, Email: {info['email']}")
    else:
        print("Contact not found.")

def delete_contact():
    name = input("Enter name to delete: ").strip()
    if name in contacts:
        del contacts[name]
        print(f"Contact '{name}' deleted.")
    else:
        print("Contact not found.")

def update_contact():
    name = input("Enter name to update: ").strip()
    if name in contacts:
        phone = input("Enter new phone number: ").strip()
        email = input("Enter new email address: ").strip()
        contacts[name] = {'phone': phone, 'email': email}
        print(f"Contact '{name}' updated.")
    else:
        print("Contact not found.")

# Main program loop
while True:
    display_menu()
    choice = input("Enter your choice (1-6): ").strip()

    if choice == '1':
        add_contact()
    elif choice == '2':
        view_contacts()
    elif choice == '3':
        search_contact()
    elif choice == '4':
        delete_contact()
    elif choice == '5':
        update_contact()
    elif choice == '6':
        print("Exiting Contact Book. Goodbye!")
        break
    else:
        print("Invalid choice. Please try again.")
