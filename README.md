# Micrograd — Building Autograd from Scratch

A hands-on implementation of a scalar-valued autograd engine and a simple neural network library, built from scratch using Python.

## Overview

This project explores the fundamentals of automatic differentiation and neural networks by implementing the core concepts from the ground up.

The goal is to understand how neural networks learn, how gradients flow through computational graphs, and how backpropagation works internally.

## Learning Objectives

- Understand computational graphs.
- Implement scalar-valued mathematical operations.
- Build an automatic differentiation engine.
- Understand derivatives and the chain rule.
- Implement backpropagation.
- Build a Multi-Layer Perceptron (MLP).
- Train a neural network on a simple dataset.

## Tech Stack

- Python 3.12
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
micrograd/
├── .venv/
├── .gitignore
├── micrograd.ipynb
├── requirements.txt
└── README.md
```

## Setup Instructions

Clone the repository:

```bash
git clone https://github.com/rupanetha/micrograd.git
cd micrograd
```

Create a virtual environment:

```bash
python3.12 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## Progress

This repository is a work in progress. Concepts and implementations will be added incrementally as I build an autograd engine and neural network from scratch.

---

**Learning by building, understanding by implementing.**