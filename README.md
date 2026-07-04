"""
Caesar Cipher Program
Encrypts and decrypts text using the Caesar Cipher algorithm.
"""


def caesar_shift(text, shift, mode="encrypt"):
    """
    Shift each letter in `text` by `shift` positions.
    mode: "encrypt" shifts forward, "decrypt" shifts backward.
    Non-alphabetic characters are left unchanged. Case is preserved.
    """
    if mode == "decrypt":
        shift = -shift

    result = []
    for char in text:
        if char.isalpha():
            base = ord('A') if char.isupper() else ord('a')
            # Shift within the 26-letter alphabet, wrapping around
            new_char = chr((ord(char) - base + shift) % 26 + base)
            result.append(new_char)
        else:
            # Keep spaces, punctuation, digits, etc. unchanged
            result.append(char)

    return "".join(result)


def encrypt(text, shift):
    return caesar_shift(text, shift, mode="encrypt")


def decrypt(text, shift):
    return caesar_shift(text, shift, mode="decrypt")


def get_shift_value():
    while True:
        try:
            return int(input("Enter shift value (integer): ").strip())
        except ValueError:
            print("Please enter a valid integer for the shift value.")


def main():
    print("=== Caesar Cipher ===")
    print("1. Encrypt a message")
    print("2. Decrypt a message")

    while True:
        choice = input("Choose an option (1 or 2): ").strip()
        if choice in ("1", "2"):
            break
        print("Invalid choice. Please enter 1 or 2.")

    message = input("Enter your message: ")
    shift = get_shift_value()

    if choice == "1":
        result = encrypt(message, shift)
        print(f"\nEncrypted message: {result}")
    else:
        result = decrypt(message, shift)
        print(f"\nDecrypted message: {result}")


if __name__ == "__main__":
    main()
