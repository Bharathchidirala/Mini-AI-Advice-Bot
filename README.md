# Mini AI Advice Bot
import random

advice = [
    "Take breaks often to stay productive.",
    "Learning every day makes you stronger.",
    "Stay positive even when things are hard.",
    "Consistency beats intensity.",
    "Experiment and don't fear mistakes."
]

print("Welcome to Mini AI Advice Bot! Type 'quit' to exit.")
while True:
    user_input = input("Ask for advice: ")
    if user_input.lower() == "quit":
        print("Goodbye!")
        break
    print("Advice:", random.choice(advice))
