import random

def hangman():
    words = ["python", "hangman", "challenge", "programming", "openai", "chatgpt"]
    word = random.choice(words).lower()
    guessed_letters = set()
    tries = 6
    word_display = ["_" for _ in word]

    print("Welcome to Hangman!")
    print(" ".join(word_display))

    while tries >
