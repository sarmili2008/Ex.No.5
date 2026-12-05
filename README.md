

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

# Aim:To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's 3rd-year or final-year project work. 

### AI Tools Required: 

# EXPERIMENT OVERVIEW

In this experiment, each student/team selects a genuine problem from their ongoing or completed 3rd-year or final-year engineering project.
The same engineering problem is given to an AI system using different prompting techniques. Students then compare the responses based on relevance, accuracy, completeness, clarity, feasibility and usefulness.
The purpose is not simply to obtain an AI-generated answer. Students must analyse how changing the prompting technique changes the quality of the solution.

EXPERIMENT PROCEDURE
Step 1 – Select the Engineering Problem
Choose one genuine problem from the student's 3rd-year or final-year project.
Step 2 – Write the Base Prompt
Write a simple prompt describing the engineering problem without using advanced prompting techniques.
Step 3 – Apply Different Prompting Techniques
Rewrite the same problem using at least four different prompting techniques.
For example:
Technique 1 – Straightforward Prompt
Suggest a method to detect crop diseases using computer vision.structure.
Run Experiments with ChatGPT:
Input the naïve prompt for each scenario and record the generated response.
Then input the corresponding basic prompt and capture that response.
Repeat this process for all selected scenarios to gather a full set of results.
Evaluate Responses : 
	Compare how ChatGPT performs when given naïve versus basic prompts and analyze the output based on Quality,Accuracy and Depth. Also analyse does ChatGPT consistently provide better results with basic prompts? Are there scenarios where naïve prompts work equally well?
Deliverables:
A table comparing ChatGPT's responses to naïve and basic prompts across all scenarios.
Analysis of how prompt clarity impacts the quality, accuracy, and depth of ChatGPT’s outputs.
Summary of findings with insights on how to structure prompts for optimal results when using ChatGPT.

#**STUDENT SUBMISSION FORMAT**
Each student/team should submit:
Project title and problem statement
Selected engineering scenario
Base prompt
Minimum four improved prompts using different techniques
AI-generated outputs
Comparison/evaluation table
Analysis and observations
Final selected prompting technique
Refined/final prompt
Engineering validation

**Conclusion**

# OUTPUT
1. Aim
   
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a Water Level Indicator project as a case study.

2. Problem Selection
   
Project Title: Automatic Water Level Indicator

Problem Description:

A water level indicator was developed to detect the amount of water present in a tank. However, the circuit did not work as expected. The system failed to indicate the correct water level due to possible hardware connection errors, sensor problems or programming mistakes.

The objective is to use different prompting techniques to identify the errors, suggest corrections and improve the overall working of the project.

3. Prompting Techniques and Examples

1. Zero-shot Prompting
   
Explanation: Asking AI to solve a problem directly without providing examples.

Prompt:

" I have developed a water level indicator using an ultrasonic sensor, but it is not working. Identify the possible errors and suggest suitable solutions."

Expected AI output:
- Check the sensor connections.
- Verify the power supply.
- Check the GPIO pin configuration.
- Verify the Python code.
- Calibrate the sensor according to the tank height.
  
2. Few-shot Prompting
  
Explanation: Providing a few examples before asking AI to solve the actual problem.

Prompt:

"My water level indicator is not working.

Example 1: If an LED does not glow, check its polarity and resistor connection.

Example 2: If the sensor gives incorrect readings, check its position and calibration.

Now identify the possible errors in my water level indicator and suggest corrections."

Expected AI output:

AI uses the given examples to identify similar problems and recommends checking the sensor, LED, wiring and calibration.

3. Chain-of-Thought Prompting

Explanation: Asking AI to solve the problem through a sequence of logical steps.

Prompt:

"Analyze my water level indicator step by step. First, identify the hardware requirements. Next, examine the possible wiring errors. Then analyze the sensor operation, check the programming logic and finally suggest a corrected design."

Expected AI output:

AI provides a structured troubleshooting process, starting from hardware inspection and ending with software correction and testing.

4. Persona Pattern

Explanation: Assigning a specific role to AI to obtain expert-level responses.

Prompt:

"Act as an experienced Electronics and Communication Engineering project guide. My water level indicator is not working. Explain the possible circuit errors, sensor problems and programming mistakes. Suggest suitable corrections and testing procedures."

Expected AI output:

AI responds like an engineering project guide and provides technical suggestions for improving the circuit.

5. Reverse Prompting

Explanation: Asking AI to generate questions to collect the necessary information before solving the problem.

Prompt:

"My water level indicator is not working. Before suggesting a solution, ask me questions about the components used, circuit connections, power supply, sensor type and observed output. Based on my answers, identify the possible errors."

Expected AI output:

AI asks questions about the hardware and working conditions before providing a suitable troubleshooting solution.

6. Graph Prompting

Explanation: Using graphical representations to understand the problem and its solution.

Prompt:

"Create a flowchart and block diagram for troubleshooting a water level indicator. Include sensor detection, signal processing, water level calculation, LED indication, buzzer alert and error checking."

Expected AI output:

AI provides a visual representation of the system architecture and troubleshooting procedure.

4. Comparative Analysis
```
Prompting technique                  Main purpose	                 Expected effectiveness
Zero-shot	                         Direct problem solving	         Moderate
Few-shot	                         Learning from examples	         Good
Chain-of-Thought	                 Step-by-step analysis	         Very good
Persona Pattern	                     Expert guidance	             Very good
Reverse Prompting	                 Collecting missing information	 Very good
Graph Prompting	                     Visual understanding	         Good
```

5. Evaluation Parameters
   
The prompting techniques can be evaluated using the following parameters:
1. Accuracy – Does AI identify the correct possible errors?
2. Clarity – Are the explanations easy to understand?
3. Completeness – Does the response cover hardware and software?
4. Relevance – Are the solutions suitable for the project?
5. Practicality – Can the suggested solutions be implemented?

6. Result
   
Different prompting techniques were applied to the Water Level Indicator project to identify possible hardware and software errors. Chain-of-Thought and Persona Pattern prompting provided structured technical guidance, while Reverse Prompting helped collect missing project information. Graph Prompting helped explain the system through diagrams.

7. Conclusion
   
This experiment demonstrates that different prompting techniques can improve AI-based engineering problem-solving. The effectiveness of the response depends on how clearly the problem is described and how the prompt is structured. Using suitable prompting techniques helps students identify errors, understand engineering concepts and develop better project solutions.

# RESULT: The prompt for the above said problem executed successfully
