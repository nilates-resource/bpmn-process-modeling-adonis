# BPMN Process Modeling — ADONIS Exercises

Introductory BPMN 2.0 process model created in **ADONIS** to practice tasks, sequence flows, and exclusive gateways.

## Repository Structure
- `models/my_morning_routine.bpmn` — Morning routine process model (`MyMorningRoutine`) with exclusive gateways and end event
- `README.md` — Project overview and structure

## Process Summary (`MyMorningRoutine`)
- Starts with `Start of the morning`, followed by `Wake up`, `Go to bathroom`, `Wash my face`, and `Make Breakfast`.
- Uses exclusive gateways (`Do i have class today?` and `Do i have any other plans?`) to route between `Get ready`, `Leave house`, `Check other plans`, and `Clean the house` before reaching `End of the morning`.

## Tools
- ADONIS (BPMN 2.0)
