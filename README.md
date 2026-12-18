# 🚁 Medicine Delivery by Drone | Agentic AI Workflow with n8n

An intelligent, rule-based drone medicine delivery workflow built using **n8n**, demonstrating automated planning, safety validation, self-correction, and human approval before delivery.

## 📌 Project Overview

This project simulates an automated medicine delivery system in which a drone is selected to transport emergency medicine to a remote village.

Before approving a delivery, the workflow checks whether the destination is permitted, evaluates the delivery plan, verifies weather and drone range, attempts to correct an unsafe plan, and requests human approval for high-risk deliveries.

The workflow demonstrates how agentic AI concepts can be implemented through automation, conditional logic, planning, reflection, and decision-making.

## 🎯 Objectives

- Automate the medicine delivery decision-making process.
- Validate delivery locations using guardrails.
- Plan drone selection based on distance and range.
- Evaluate delivery plans using a critic and reflection mechanism.
- Automatically attempt to correct an unsafe plan.
- Include human approval for high-risk deliveries.
- Store delivery outcomes in a Data Table for workflow memory.

## ✨ Features

- **Manual Trigger:** Start the workflow manually for testing.
- **Guardrail Check:** Reject deliveries to restricted locations.
- **ReAct Planner Simulation:** Select a drone and calculate estimated delivery time.
- **Critic Reflection:** Evaluate the safety of the selected delivery plan.
- **Plan Correction:** Select an alternative drone when the initial plan fails.
- **Safety Recheck:** Verify the corrected plan before continuing.
- **Human-in-the-Loop:** Require manager approval for high-risk deliveries.
- **Automated Decision:** Approve low-risk deliveries automatically.
- **Workflow Memory:** Store delivery records in an n8n Data Table.

## 🔄 Workflow Architecture

Manual Trigger  
↓  
Delivery Request  
↓  
Guardrail Check  
↓  
ReAct Planner  
↓  
Critic Reflection  
↓  
Safety Decision  
↓  
Correct Delivery Plan (if needed)  
↓  
Critic Recheck  
↓  
Retry Safety Decision  
↓  
High Risk Check  
↓  
Human Approval / Automatic Approval  
↓  
Approved / On Hold / Rejected  
↓  
Save Delivery Record

## 🛠️ Technologies Used

- n8n Workflow Automation
- JavaScript
- IF Nodes and Conditional Logic
- Code Nodes
- Data Tables
- Agentic AI Concepts
- Human-in-the-Loop Decision Making

## 🚀 How to Run

1. Open your n8n instance.
2. Import the exported workflow JSON file, if included in this repository.
3. Open the `Delivery Request` node.
4. Enter the test values.
5. Click **Execute Workflow**.
6. Check the execution status of each node.
7. Inspect the final Code node output.
8. Check the Data Table for stored delivery records.

## 🧪 Example Test Scenarios

| Scenario | Input Condition | Expected Result |
|---|---|---|
| Successful delivery | Clear weather, allowed location, manager approves | APPROVED |
| Manager rejection | High risk, manager rejects | ON HOLD |
| Unsafe weather | Stormy weather | REJECTED |
| Restricted location | Location not allowed | REJECTED |
| Initial drone unsuitable | Distance exceeds initial drone range | Alternative drone selected and plan rechecked |

## 📤 Sample Output

```json
{
  "customerName": "Priya",
  "village": "Green Village",
  "medicine": "Emergency Medicine",
  "selectedDrone": "Drone B",
  "distanceKm": 30,
  "attempts": 2,
  "deliveryStatus": "APPROVED",
  "message": "Manager approved the delivery plan"
}
```

## 🧠 Agentic AI Concepts Demonstrated

- Planning
- Reasoning through predefined rules
- Reflection and critic evaluation
- Self-correction
- Safety guardrails
- Conditional decision-making
- Human approval
- Persistent workflow records

## ⚠️ Project Limitations

This is an educational simulation built in n8n.

- It does not control a physical drone.
- It does not actually transport medicine.
- The planner and critic use programmed JavaScript rules rather than a live LLM.
- Weather, drone range, risk, and approval are simulated using input values.

## 🔮 Future Enhancements

- Integrate a live AI model for dynamic planning and reasoning.
- Connect real-time weather APIs.
- Integrate drone tracking and GPS.
- Add delivery notifications.
- Build a dashboard for monitoring delivery status.
- Improve memory with historical delivery analysis.

## 👩‍💻 Project Purpose

This project was developed as a learning exercise to explore agentic AI concepts and intelligent workflow automation using n8n.

---

⭐ If you find this project interesting, feel free to explore the workflow and its decision-making process.
