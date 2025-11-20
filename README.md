# Simple Reflex Vaccum Agent 

This project implements a Simple Reflex Agent, an AI agent that chooses actions based only on the current situation using simple if-else rules.

## How it Works

The agent looks at the current input (percept).

It follows predefined rules.
It does not use memory or past history.

## Example
if percept == "DIRTY":
    action = "CLEAN"
else:
    action = "MOVE"


# Run
python main.py

# Files

agent.py – Simple Reflex Agent logic
environment.py – Environment setup
main.py – Runs the agent


