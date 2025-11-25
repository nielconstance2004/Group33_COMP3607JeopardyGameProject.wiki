# Design Documentation

## Architecture Overview
The application follows a layered architecture with clear separation of concerns:
- *Model Layer*: Data entities (Player, Question, TurnRecord)
- *Engine Layer*: Core game logic (GameEngine, EventLogger)
- *Loader Layer*: File parsing (CSV, JSON, XML)
- *Scoring Layer*: Flexible scoring strategies
- *Report Layer*: Report generation

## Design Patterns Implemented

### 1. Factory Pattern
*Location*: QuestionLoaderFactory
*Purpose*: Creates appropriate question loaders based on file extension
*Justification*: Encapsulates object creation logic and makes it easy to add new file formats

### 2. Builder Pattern  
*Location*: QuestionBuilder
*Purpose*: Constructs complex Question objects step by step
*Justification*: Simplifies object creation with many optional parameters

### 3. Strategy Pattern
*Location*: ScoringStrategy and implementations
*Purpose*: Enables different scoring algorithms
*Justification*: Allows runtime selection of scoring behavior (penalty vs no-penalty)

### 4. Singleton Pattern
*Location*: GameEngine, EventLogger
*Purpose*: Ensures single instance of core components
*Justification*: Centralized control over game state and logging

## SOLID Principles Application

### Single Responsibility Principle (SRP)
- Each class has a single, well-defined responsibility
- Examples: 
  - CsvQuestionLoader only handles CSV parsing
  - ReportGenerator only handles report creation
  - SimpleScoringStrategy only handles scoring logic

### Open/Closed Principle (OCP)
- Systems are open for extension but closed for modification
- Examples:
  - New file formats can be added without modifying existing loaders
  - New scoring strategies can be added without changing game engine

### Liskov Substitution Principle (LSP)
- All QuestionLoader implementations are interchangeable
- All ScoringStrategy implementations can be substituted

### Interface Segregation Principle (ISP)
- Small, focused interfaces (QuestionLoader, ScoringStrategy)
- Clients only depend on methods they use

### Dependency Inversion Principle (DIP)
- High-level modules depend on abstractions
- GameEngine depends on ScoringStrategy interface, not concrete implementations

## Class Diagram
<img width="1197" height="1160" alt="COMP 3607 Diagrams-Project - Class Diagram drawio (2)" src="https://github.com/user-attachments/assets/11362ce7-a448-4555-96f6-dd96a7b4f0b1" />
