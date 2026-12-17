# Spam-E-mail-Detection

email = input("Enter your email message: ")

spam_words = ["win", "prize", "free", "offer",
              "money", "lottery", "claim"]

email = email.lower()

found = False

for word in spam_words:
    if word in email:
        found = True
        break

if found:
    print("Result: Spam Email")
else:
    print("Result: Not Spam Email")

