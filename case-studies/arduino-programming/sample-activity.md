# Sample practical activity: condition-controlled lighting

**Status:** Newly prepared English teaching example based on the Week 3 activity described in the original BAP project. This is not a reproduction of the original worksheet or code.

## Learning objectives

By the end of this activity, a learner should be able to:

- Explain the relationship between a sensor reading, a threshold and a conditional statement.
- Predict the output of a conditional program before running it.
- Implement the decision logic and verify the resulting LED state.
- Identify and explain an incorrect condition or boundary case.

## Equipment and prerequisites

Arduino Uno, a light-dependent resistor, suitable resistors, an LED, a breadboard and jumper wires. Students need introductory knowledge of digital and analog input/output, variables and relational operators. Follow the board's electrical ratings and safe low-voltage wiring practices.

## Learning task

1. Identify the input, decision rule and intended output.
2. Decide which sensor-reading direction represents darker conditions by observing the chosen circuit's readings.
3. Select a threshold and write the decision logic in pseudocode.
4. Assemble and inspect the circuit with the instructor.
5. Implement the decision using the course's programming environment.
6. Run tests on both sides of the threshold and explain what happens at the exact boundary.
7. Change the threshold and predict the new behavior before performing a second test.

## Expected behavior

| Test condition | Expected behavior |
| --- | --- |
| Dark-side reading | LED on |
| Bright-side reading | LED off |
| Exact threshold | Consistent with the explicitly defined comparison rule |

Actual numerical readings depend on the circuit, sensor and environment. The learner should not assume a universal threshold or sensor polarity.

## Evidence of learning

Ask each student to provide their algorithm, predictions, a small test table and an explanation of a boundary case. A functioning circuit alone is insufficient evidence of conceptual understanding.

The instructor can check whether the learner understands the conditions rather than relying on copied code. This activity does not include original project source code or student submissions.
