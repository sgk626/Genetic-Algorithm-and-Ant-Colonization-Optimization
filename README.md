# Genetic-Algorithm-and-Ant-Colonization-Optimization
An optimization study using Metaheuristic algorithms (Genetic Algorithm and Ant Colony Optimization) to solve a complex joint scheduling problem for delivery trucks and multi-skilled technicians

Delivery & Installation Scheduling Optimization
Project Overview
This project addresses a complex joint scheduling and routing problem: coordinating a fleet of delivery trucks and a multi-skilled technician workforce. The goal is to identify an optimal schedule that minimizes total operational costs while strictly adhering to logistics and labor constraints. The study explores and compares two primary metaheuristic approaches: Genetic Algorithms (GA) and Ant Colony Optimization (ACO).

Problem Statement  
The system manages the delivery of machines and their subsequent installation by technicians. Key challenges include:
- Time Windows: Deliveries must occur within specific customer-requested windows.
- Skill Compatibility: Technicians must possess the specific skills required for the machine they are assigned to install.
- Precedence Constraints: Installation can only occur at least one day after the machine has arrived.
- Labor Regulations: Technicians are mandated to have specific rest periods (e.g., no more than 5 consecutive working days).
- Resource Limits: Managing truck capacity and daily travel distance limits for both trucks and technicians.

Algorithms Implemented  
The repository contains implementations of several metaheuristic variants:
1. Genetic Algorithm (GA):  
  - One-Point and Two-Point Crossover (CXOnePoint, CXTwoPoint).
  - Generational replacement with and without Elitism.
  - Tournament selection and uniform integer mutation.
2. Ant Colony Optimization (ACO):
  - Constructive search using pheromone trails and heuristic information.

Key Findings  
Computational experiments across multiple datasets demonstrated that:
- The GA with Two-Point Crossover (CXTwoPoint) achieved the lowest total cost among the GA family and outperformed the implemented ACO model.
- Truck distance violations and truck capacity were identified as the largest contributors to total cost in several scenarios.

Technology Stack
- Language: Python 
- Libraries: * DEAP: Used as the primary framework for Genetic Algorithm operators and evolution.
  - Matplotlib: Used for visualizing cost breakdowns and performance metrics.
  - NumPy: Utilized for numerical operations and data handling.

Repository Structure
- NEW_CIO Assignment_GA_AddValidation_CXTwoPoint_GEN1000.ipynb: GA implementation with Two-Point crossover (Best performing model).
- NEW_CIO_Assignment_GA_AddValidation_Elitism.ipynb: GA implementation incorporating elitism mechanisms.
- NEW_CIO_Assignment_ACO_AddValidation_Final.ipynb: Final implementation of the Ant Colony Optimization model.
