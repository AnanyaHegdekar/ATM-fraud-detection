import tkinter as tk
from tkinter import messagebox
import cv2

class ATM:
    def __init__(self, root):
        self.root = root
        self.root.title("ATM Machine")
        self.root.geometry("400x500")
        self.root.config(bg="lightblue")
        
        # Store multiple credit card details (sample data)
        self.cards = {
            "1234567890123456": {"pin": "1234", "balance": 1000.00},
            "9876543210987654": {"pin": "5678", "balance": 500.00},
        }
        self.current_card = None
        
        # Main screen
        self.create_main_screen()
    
    def create_main_screen(self):
        self.clear_screen()
        tk.Label(self.root, text="Welcome to ATM", font=("Arial", 20), bg="lightblue").pack(pady=20)
        
        # Buttons for login and register
        tk.Button(self.root, text="Login", font=("Arial", 14), bg="green", fg="white", command=self.create_login_screen).pack(pady=20)
        tk.Button(self.root, text="Register New Card", font=("Arial", 14), bg="blue", fg="white", command=self.create_register_screen).pack(pady=20)
    
    def create_login_screen(self):
        self.clear_screen()
        tk.Label(self.root, text="Login to ATM", font=("Arial", 20), bg="lightblue").pack(pady=20)
        
        tk.Label(self.root, text="Enter your Card Number", font=("Arial", 14), bg="lightblue").pack(pady=10)
        self.card_var = tk.StringVar()
        tk.Entry(self.root, textvariable=self.card_var, font=("Arial", 16)).pack(pady=10)
        
        tk.Label(self.root, text="Enter your PIN", font=("Arial", 14), bg="lightblue").pack(pady=10)
        self.pin_var = tk.StringVar()
        tk.Entry(self.root, textvariable=self.pin_var, font=("Arial", 16), show="*").pack(pady=10)
        
        tk.Button(self.root, text="Submit", font=("Arial", 14), bg="green", fg="white", command=self.validate_credentials).pack(pady=20)
    
    def create_register_screen(self):
        self.clear_screen()
        tk.Label(self.root, text="Register New Card", font=("Arial", 20), bg="lightblue").pack(pady=20)
        
        tk.Label(self.root, text="Enter New Card Number", font=("Arial", 14), bg="lightblue").pack(pady=10)
        self.new_card_var = tk.StringVar()
        tk.Entry(self.root, textvariable=self.new_card_var, font=("Arial", 16)).pack(pady=10)
        
        tk.Label(self.root, text="Set a PIN", font=("Arial", 14), bg="lightblue").pack(pady=10)
        self.new_pin_var = tk.StringVar()
        tk.Entry(self.root, textvariable=self.new_pin_var, font=("Arial", 16), show="*").pack(pady=10)
        
        tk.Label(self.root, text="Initial Deposit Amount", font=("Arial", 14), bg="lightblue").pack(pady=10)
        self.new_balance_var = tk.DoubleVar()
        tk.Entry(self.root, textvariable=self.new_balance_var, font=("Arial", 16)).pack(pady=10)
        
        tk.Button(self.root, text="Register", font=("Arial", 14), bg="blue", fg="white", command=self.register_card).pack(pady=20)
        tk.Button(self.root, text="Back", font=("Arial", 14), bg="gray", fg="white", command=self.create_main_screen).pack(pady=10)
    
    def register_card(self):
        card_number = self.new_card_var.get()
        pin = self.new_pin_var.get()
        balance = self.new_balance_var.get()
        
        # Validate input
        if not card_number or not pin or balance < 0:
            messagebox.showerror("Error", "Invalid input. Please try again.")
            return
        
        if card_number in self.cards:
            messagebox.showerror("Error", "Card number already exists.")
            return
        
        # Add the new card to the system
        self.cards[card_number] = {"pin": pin, "balance": balance}
        messagebox.showinfo("Success", "Card registered successfully!")
        self.create_main_screen()
    
    def validate_credentials(self):
        card_number = self.card_var.get()
        pin = self.pin_var.get()
        
        if card_number in self.cards:
            if self.cards[card_number]["pin"] == pin:
                self.current_card = card_number
                messagebox.showinfo("Success", "Card and PIN verified successfully!")
                self.create_options_screen()
            else:
                messagebox.showerror("Error", "Incorrect PIN. A photo will be taken.")
                self.capture_photo()
        else:
            messagebox.showerror("Error", "Invalid card number. Please try again.")
    
    def capture_photo(self):
        try:
            # Open webcam
            cap = cv2.VideoCapture(0)
            if not cap.isOpened():
                raise Exception("Webcam not accessible.")
            
            # Read a frame
            ret, frame = cap.read()
            if ret:
                # Save the image
                photo_path = "intruder.jpg"
                cv2.imwrite(photo_path, frame)
                messagebox.showinfo("Photo Captured", f"Photo saved as {photo_path}.")
            else:
                messagebox.showerror("Error", "Failed to capture photo.")
            
            # Release the webcam
            cap.release()
        except Exception as e:
            messagebox.showerror("Error", f"An error occurred: {e}")
    
    def create_options_screen(self):
        self.clear_screen()
        tk.Label(self.root, text="Choose an Option", font=("Arial", 20), bg="lightblue").pack(pady=20)
        
        tk.Button(self.root, text="1. Balance Inquiry", font=("Arial", 14), width=20, command=self.balance_inquiry).pack(pady=10)
        tk.Button(self.root, text="2. Deposit", font=("Arial", 14), width=20, command=self.deposit_screen).pack(pady=10)
        tk.Button(self.root, text="3. Withdraw", font=("Arial", 14), width=20, command=self.withdraw_screen).pack(pady=10)
        tk.Button(self.root, text="4. Exit", font=("Arial", 14), width=20, bg="red", fg="white", command=self.exit_atm).pack(pady=10)
    
    def balance_inquiry(self):
        balance = self.cards[self.current_card]["balance"]
        messagebox.showinfo("Balance Inquiry", f"Your current balance is: ${balance:.2f}")
        self.create_options_screen()
    
    def deposit_screen(self):
        self.clear_screen()
        tk.Label(self.root, text="Enter amount to deposit", font=("Arial", 20), bg="lightblue").pack(pady=20)
        self.amount_var = tk.DoubleVar()
        tk.Entry(self.root, textvariable=self.amount_var, font=("Arial", 16)).pack(pady=10)
        tk.Button(self.root, text="Deposit", font=("Arial", 14), bg="green", fg="white", command=self.deposit).pack(pady=20)
    
    def deposit(self):
        amount = self.amount_var.get()
        if amount > 0:
            self.cards[self.current_card]["balance"] += amount
            messagebox.showinfo("Success", f"${amount:.2f} deposited successfully!")
        else:
            messagebox.showerror("Error", "Enter a valid amount.")
        self.create_options_screen()
    
    def withdraw_screen(self):
        self.clear_screen()
        tk.Label(self.root, text="Enter amount to withdraw", font=("Arial", 20), bg="lightblue").pack(pady=20)
        self.amount_var = tk.DoubleVar()
        tk.Entry(self.root, textvariable=self.amount_var, font=("Arial", 16)).pack(pady=10)
        tk.Button(self.root, text="Withdraw", font=("Arial", 14), bg="green", fg="white", command=self.withdraw).pack(pady=20)
    
    def withdraw(self):
        amount = self.amount_var.get()
        balance = self.cards[self.current_card]["balance"]
        if 0 < amount <= balance:
            self.cards[self.current_card]["balance"] -= amount
            messagebox.showinfo("Success", f"${amount:.2f} withdrawn successfully!")
        elif amount > balance:
            messagebox.showerror("Error", "Insufficient funds.")
        else:
            messagebox.showerror("Error", "Enter a valid amount.")
        self.create_options_screen()
    
    def exit_atm(self):
        messagebox.showinfo("Goodbye", "Thank you for using the ATM. Goodbye!")
        self.root.quit()
    
    def clear_screen(self):
        for widget in self.root.winfo_children():
            widget.destroy()

# Run the application
root = tk.Tk()
app = ATM(root)
root.mainloop()
