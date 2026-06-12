# Student Grade Calculator - Project 2

**Developer:** Narendra Singh
**Organization:** DecodeLabs (Industrial Training Kit - Batch 2026)

## Overview
The Student Grade Calculator is a deterministic Java application designed to process academic data with absolute precision. This project moves beyond basic arithmetic to implement robust data processing, conditional branching, and defensive programming techniques. It categorizes user data into accurate academic grades based on rigid logic.

## Key Features
* **Dynamic Input Handling:** Accepts marks for a user-defined number of subjects.
* **Defensive Programming:** Validates inputs strictly, rejecting marks below 0 or above 100 to maintain data integrity.
* **Robust Buffer Management:** Implements string parsing (`Integer.parseInt(sc.nextLine())`) to eliminate Scanner buffer traps and ghost newlines.
* **High-Precision Mathematics:** Utilizes explicit type casting to preserve decimal precision during average percentage calculations.
* **Deterministic Logic Ladder:** Evaluates grades exhaustively based on strict, predefined percentage thresholds.
* **Clean Formatting:** Uses formatted print statements (`printf`) for professional output presentation.

## Technical Architecture
The system is built on the Input-Process-Output (IPO) Model:
1. **Input (Acquisition):** Bridges the external environment with the JVM, collecting raw integer marks and verifying constraints.
2. **Process (Transformation):** Accumulates totals within a scalable loop, calculates precise averages, and navigates a logical ladder to determine the final grade.
3. **Output (Presentation):** Refines and displays the calculated data back to the user in a formatted, readable structure.

## Grading Scale
* 90% and above: Grade A
* 80% to 89.99%: Grade B
* 70% to 79.99%: Grade C
* 60% to 69.99%: Grade D
* Below 60%: Grade F

## How to Run
1. Ensure you have the Java Development Kit (JDK) installed on your system.
2. Open your terminal or command prompt.
3. Navigate to the directory containing the source code.
4. Compile the program using the following command:
   `javac StudentGradeCalculator.java`
5. Execute the compiled application:
   `java StudentGradeCalculator`
6. Follow the on-screen prompts to enter the number of subjects and their respective marks.
