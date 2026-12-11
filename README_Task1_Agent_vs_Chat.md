
TASK 1 AGENT VS CHAT APP

1. Comparison between Chat App and AI Agent

Chat App

1. It usually makes one LLM call for each message.
2. It mainly gives text answers to users.
3. The user needs to ask questions step by step.
4. It is useful for simple questions and explanations.
5. It usually completes the work in one response.

AI Agent

1. It performs multiple steps to complete a task.
2. It can use different tools to perform actions.
3. It can understand the goal and decide what to do next.
4. It is useful for completing business tasks.
5. It may make 5 to 20 calls to complete a task.

2. Three Business Tasks That Need an AI Agent

1. Sales Report: It collects sales details, calculates the total and prepares a report.
2. Customer Support: It checks customer problems, searches company details and prepares answers.
3. IT Support: It checks system problems, finds possible reasons and creates support tickets.

3. Three Tasks Better for Chat App or Simple Scripts

1. Learning Programming: A normal chat app can explain programming concepts.
2. Temperature Conversion: A simple Python program can convert Celsius into Fahrenheit.
3. File Renaming: A simple script can rename multiple files automatically.

4. ReAct Pattern

Task: Find the total sales of last month and send an email summary to the manager.

Thought 1: First, I need to find the sales details of last month.

Action 1: Use the get_sales tool to get the November sales.

Observation 1: The total sales for November are 530000.

Thought 2: Now I have the sales amount. I need to prepare an email for the manager.

Action 2: Use the draft_email tool to create an email with the sales details.

Observation 2: The email draft has been created successfully for manager@example.com.

Thought 3: The sales details are collected and the email draft is ready.

Final Answer: The total sales for November were 530000. The email draft was successfully created for the manager.

5. Tools Required

1. get_sales: Used to collect monthly sales details.
2. draft_email: Used to prepare an email for the manager.

A calendar tool can also be used to identify the previous month automatically.

6. Risks of Running an AI Agent Without Limits

1. The agent may repeat the same task many times and waste time.
2. It may use too much money and API tokens.
3. It may make wrong decisions or perform unwanted actions.
4. We should use limits, permissions and human approval to keep the agent safe.

Conclusion

An AI agent can complete tasks by using different tools and making decisions step by step. A chat app mainly provides answers, but an AI agent can perform actions to achieve a goal.