# Requirement Analysis in Software Development

## Introduction
This repository explains the process of **Requirement Analysis** in the Software Development Life Cycle (SDLC).  
Its purpose is to document the concepts, importance, activities, and examples of Requirement Analysis, with a focus on a **Booking Management System** case study.

---

## What is Requirement Analysis?
Requirement Analysis is the process of **gathering, understanding, and defining the needs of stakeholders** for a software project.  
It ensures that the development team builds a system that meets business goals and user expectations.

- It acts as the **foundation of the SDLC**.  
- It helps prevent misunderstandings between developers, clients, and users.  
- Without it, projects risk delivering software that does not solve the intended problem.

---

## Why is Requirement Analysis Important?
Requirement Analysis is critical in SDLC because it:

1. **Clarifies project goals**  
   - Ensures all stakeholders agree on what the system should achieve.  

2. **Prevents costly mistakes**  
   - Identifies potential issues early before development begins.  

3. **Improves communication**  
   - Provides a clear reference for developers, testers, and clients.  

---

## Key Activities in Requirement Analysis
The main activities include:

- **Requirement Gathering**  
  Collecting needs from clients, users, and stakeholders.  

- **Requirement Elicitation**  
  Engaging stakeholders through interviews, workshops, or surveys.  

- **Requirement Documentation**  
  Writing clear, structured requirements for future reference.  

- **Requirement Analysis and Modeling**  
  Breaking down and modeling requirements with diagrams or workflows.  

- **Requirement Validation**  
  Reviewing with stakeholders to confirm requirements are accurate.  

---

## Types of Requirements

### Functional Requirements
Define **what the system should do**.  
Examples for the booking management project:  
- Users can **search for available rooms** by date.  
- The system allows **booking confirmation** with payment.  
- Admins can **manage room availability**.  

### Non-functional Requirements
Define **how the system should perform**.  
Examples for the booking management project:  
- The system should handle **500 concurrent users** without crashing.  
- Average **page load time must be under 2 seconds**.  
- The system must comply with **data privacy and security standards**.  

---

## Use Case Diagrams
Use Case Diagrams show the **interactions between users (actors) and the system**.  
They are useful for visualizing requirements at a high level.  

Example: A booking system where the main actors are **Customer** and **Admin**.  

![Use Case Diagram](alx-booking-uc.png)  

---

## Acceptance Criteria
Acceptance Criteria are the **conditions that must be met** for a feature to be considered complete.  
They ensure alignment between developers and stakeholders.  

Example for **Checkout feature** in the booking system:  
- The system must allow users to add booking details to a cart.  
- The system must calculate the total cost (room + taxes).  
- The user must be able to pay securely using credit card or PayPal.  
- A confirmation email must be sent after successful payment.  

---
