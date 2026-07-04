# Caesar Cipher

A simple Python program to encrypt and decrypt text using the classic Caesar Cipher algorithm.

## Features

- Encrypt or decrypt any message with a chosen integer shift value
- Preserves letter case (uppercase stays uppercase, lowercase stays lowercase)
- Leaves spaces, punctuation, and numbers unchanged
- Supports negative shifts and shifts larger than 26 (wraps around the alphabet automatically)

## Requirements

- Python 3.x
- No external dependencies

## Usage

Run the script from your terminal:

```bash
python3 caesar_cipher.py
```

You'll be prompted to:
1. Choose whether to encrypt (`1`) or decrypt (`2`)
2. Enter your message
3. Enter a shift value (an integer)

### Example

```
=== Caesar Cipher ===
1. Encrypt a message
2. Decrypt a message
Choose an option (1 or 2): 1
Enter your message: Hello, World!
Enter shift value (integer): 3

Encrypted message: Khoor, Zruog!
```

To reverse it, choose option `2`, enter `Khoor, Zruog!` as the message, and `3` as the shift — you'll get back `Hello, World!`.

## How It Works

Each letter in the message is shifted forward (encrypt) or backward (decrypt) through the alphabet by the given number of positions, wrapping around using modulo 26 arithmetic. Non-alphabetic characters are passed through unchanged.

## License

Free to use and modify.
