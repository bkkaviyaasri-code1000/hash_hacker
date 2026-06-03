def password_checker(password):
    if len(password) >= 8:
        return "Strong Password"
    else:
        return "Weak Password"

password = input("Enter password: ")
print(password_checker(password))
