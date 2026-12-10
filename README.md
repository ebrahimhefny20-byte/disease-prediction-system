# HealthCare Management and Disease Prediction System

**Course:** Data Structures (CF216) - Innovation University - Faculty of Computers & Information Technology
**Academic Year:** 2026/2027
**Teaching Assistants:** Eng. Fady / Eng. Shaimaa

## Team Members

| Name | University ID | Group |
|------|---------------|-------|
| Ebrahem Hefny | 25030512 | G6 |
| Ali Mohamed Abdeftah | 25030266 | G6 |
| Abdelrahman Ezz Eldin Elsayed | 24030319 | G5 |
| Reem Hamad Ebrahim | 24030283 | G9 |

## Description

A C++ console application that registers patients, predicts the most likely disease from their symptoms (18 diseases in the database) and manages patient records.

**Data structures used:** Array, Doubly Linked List, Binary Search Tree, Stack, Queue.

## Features

- Add patient: personal info, BMI, chronic diseases, temperature, symptoms
- Disease prediction with match percentage and advice
- Search by ID (BST) and by name
- Undo last registration (Stack)
- Waiting queue and serve next patient (Queue)
- Show all patients (BST inorder) and linked list
- Statistics (patients, BST height, queue size)
- Save records to `patients.txt`

## How to Run

1. Install a C++ compiler (g++ or Visual Studio).
2. Compile:
   ```
   g++ DiseasePrediction.cpp -o disease
   ```
3. Run:
   ```
   ./disease        # Linux / Mac
   disease.exe      # Windows
   ```
4. Choose an option from the menu (1 to 12).

## Folder Structure

```
1_Source_Code/   -> DiseasePrediction.cpp
2_Report/        -> Project_Report.pdf
3_Presentation/  -> Presentation.pptx
4_GitHub_Link.txt
```

> Note: this is an educational project, not a real medical diagnosis tool.
