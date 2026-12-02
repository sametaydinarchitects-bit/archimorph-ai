# ArchiMorph AI: Generative Adaptive Reuse & Spatial Layout Assistant
Final project for the Building AI course

## Summary
ArchiMorph AI is a generative architectural AI tool that scans existing historic or underutilized buildings and proposes optimal interior floor plan layouts, structural reinforcement paths, and sustainable material reuse strategies.

## Background
In rapidly evolving cities, demolishing old buildings generates massive carbon emissions and erases cultural memory, yet adaptive reuse is often avoided because irregular geometries and load-bearing constraints make redesigning slow and expensive. As an architect, I want to use AI to turn complex existing floor plans into flexible, code-compliant, and human-centered architectural layouts within minutes.

## How is it used?
Architects, urban designers, and municipalities upload a 3D scan or floor plan of an existing building, set programmatic requirements (such as housing, co-working spaces, and accessibility rules), and interactively explore AI-generated spatial configurations. Architects save weeks of trial-and-error drafting, while cities preserve architectural heritage and reduce construction waste.

## Data sources and AI methods
The system relies on historical and contemporary architectural floor plans (CAD/BIM files), 3D LiDAR point-cloud scans, structural load tables, and municipal zoning regulations. Computer Vision and Graph Neural Networks (GNNs) convert raw scans into structured spatial graphs, while Diffusion Models and Multi-Objective Optimization algorithms generate and score layout alternatives based on natural light and minimal structural intervention.

## Challenges
ArchiMorph AI cannot detect hidden structural decay (such as internal moisture damage or corroded rebar) that requires on-site engineering inspection, nor can it make cultural or aesthetic judgments about which historical elements carry emotional value. Additionally, local building codes vary widely and require regional calibration.

## What next?
To take this project forward, I would collaborate with structural engineers and local municipalities to build a pilot dataset of historic buildings and develop a prototype plugin for standard BIM software.

## Acknowledgments
Inspired by research on generative architectural design, adaptive reuse, and the Building AI course by the University of Helsinki and MinnaLearn.
