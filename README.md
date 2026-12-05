# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date:05-12-2026
# Register no.212225240005
# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

# AI Tools Required: 
ChatGPT – To design prompts and generate intelligent responses.



Google Gemini – To compare AI-generated outputs.



Python – To implement a simple command-line application.



Visual Studio Code – To write and execute the Python program.

# Explanation: 
Prompt:
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
Procedure:
1. Define the core requirements of a personal productivity assistant.
2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).
3. Simulate natural user interaction through a simple interface or command-line system.
4. Collect feedback or inputs from users and adapt responses accordingly.
5. (Optional) Integrate basic memory to simulate preference adaptation.
EXPECTED OUTPUT: - (attached the drive link)
Output (Example Response by LLM):
Personal Productivity Assistant Features:
1. Daily Task Manager:
o Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM").
o Organize tasks by priority and deadline.
o Provide daily summaries and pending items.
2. Smart Scheduler:
o Schedule events and set reminders using contextual understanding.
o Notify user of overlapping appointments or free time slots.
3. Wellness Tips Generator:
o Suggest daily wellness advice (hydration, exercise, screen-time breaks).
o Adapt suggestions based on past user preferences and responses.

# Output:
The application uses three levels of prompt engineering.
# A. Basic Prompt
# Prompt:
Help me organize my daily tasks.

# Expected Output:
Daily Task List:
1. Complete college assignments.
2. Study for examinations.
3. Attend college classes.
4. Exercise for 20 minutes.
5. Revise the day's lessons.

# Intermediate Prompt
# Prompt:
Act as a personal productivity assistant.
Organize my tasks based on priority and time.

Tasks:
1. Complete Python assignment by 5 PM.
2. Study Data Science at 7 PM.
3. Exercise for 20 minutes.
4. Prepare for tomorrow's class.

Display the tasks in a table.

# Expected Output:
<img width="434" height="163" alt="image" src="https://github.com/user-attachments/assets/4cecd1c1-994e-4486-9d8a-8bb78d13d86b" />

# Advanced Prompt
# Prompt:
You are an intelligent personal productivity assistant.

Your responsibilities are:
1. Manage daily tasks.
2. Organize tasks according to priority.
3. Schedule reminders.
4. Suggest daily wellness tips.
5. Identify schedule conflicts.
6. Provide a daily progress summary.

Interact naturally with the user.
If the user changes their preferences,
adapt your future suggestions accordingly.

Give simple, clear and useful responses.

# Expected Output:
<img width="419" height="170" alt="image" src="https://github.com/user-attachments/assets/39b79f9b-d927-4627-b987-cfeea37f43fe" />

<img width="420" height="271" alt="image" src="https://github.com/user-attachments/assets/fa485b47-c987-4745-8618-0827045dd331" />

# Flow chart:
<img width="468" height="385" alt="image" src="https://github.com/user-attachments/assets/40c05472-6f3f-4a5f-875b-9332af02c06e" />

# Python Program
```

# Personal Productivity Assistant

tasks = []

def add_task():
    task = input("Enter your task: ")
    priority = input("Enter priority (High/Medium/Low): ")
    deadline = input("Enter deadline: ")

    tasks.append({
        "task": task,
        "priority": priority,
        "deadline": deadline
    })

    print("Task added successfully!")

def view_tasks():
    if not tasks:
        print("No tasks available.")
    else:
        print("\n----- DAILY TASKS -----")
        for i, task in enumerate(tasks, 1):
            print(f"{i}. {task['task']}")
            print("Priority:", task['priority'])
            print("Deadline:", task['deadline'])

def wellness_tips():
    print("\n----- WELLNESS TIPS -----")
    print("1. Drink enough water.")
    print("2. Exercise for 20 minutes.")
    print("3. Take regular study breaks.")
    print("4. Maintain proper sleep.")

def main():
    while True:
        print("\nPERSONAL PRODUCTIVITY ASSISTANT")
        print("1. Add Daily Task")
        print("2. View Daily Tasks")
        print("3. Wellness Tips")
        print("4. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_task()
        elif choice == "2":
            view_tasks()
        elif choice == "3":
            wellness_tips()
        elif choice == "4":
            print("Thank you for using the assistant!")
            break
        else:
            print("Invalid choice. Try again.")

main()
```
# Comparison of Prompt Outputs:
<img width="252" height="121" alt="image" src="https://github.com/user-attachments/assets/b30dea38-aa19-4adf-80eb-5992f2400543" />

# Result: 
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
 Understand how to tailor LLM prompts to real-life applications.
 Foster creativity by designing features suited to their personal or academic lives.
 Learn prompt engineering techniques for optimal interaction with AI tools.
 Experience the versatility and utility of generative AI in solving everyday problems.
