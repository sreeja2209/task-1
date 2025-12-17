#TASK1: Build a rule-based chatbot using if-else or pattern matching.
Your chatbot must:
✔ Have predefined rules
✔ Recognize basic inputs
✔ Give appropriate responses
✔ Handle unmatched queries with a default message
print("Welcome to the Rule-Based Chatbot!")
print("Type 'bye' to exit.\n")

while True:
    user_input = input("You: ").lower()

    if user_input in ["hi", "hello", "hey"]:
        print("Bot: Hey! How can I help you today?")

    elif "your name" in user_input:
        print("Bot: I am ChatBot, your virtual assistant!")

    elif "how are you" in user_input:
        print("Bot: I'm doing great! Thanks for asking.")

    elif "your age" in user_input:
        print("Bot: I don't have an age, but I am learning every day!")

    elif "help" in user_input:
        print("Bot: Sure! Tell me what you need help with.")

    elif user_input in ["bye", "exit", "quit"]:
        print("Bot: Goodbye! Have a great day ")
        break

    else:
        print("Bot: Sorry, I didn't understand that.")
        
    
