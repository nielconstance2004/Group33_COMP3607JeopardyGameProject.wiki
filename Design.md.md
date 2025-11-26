# Design Documentation

## Architecture Overview
The application follows a layered architecture with clear separation of concerns:

- **Model Layer**: Data entities (`Player`, `Question`, `TurnRecord`, `QuestionBuilder`)
- **Engine Layer**: Core game logic (`GameEngine`, `EventLogger`) 
- **Loader Layer**: File parsing implementations (`CsvQuestionLoader`, `JsonQuestionLoader`, `XmlQuestionLoader`)
- **Scoring Layer**: Flexible scoring strategies (`ScoringStrategy`, `SimpleScoringStrategy`)
- **Report Layer**: Report generation (`ReportGenerator`)
- **Factory Layer**: Object creation (`QuestionLoaderFactory`)

This modular architecture ensures each component has a single responsibility and can be developed, tested, and maintained independently.

## Design Patterns Implemented

### 1. Factory Pattern
**Location**: `QuestionLoaderFactory`  
**Purpose**: Creates appropriate question loaders based on file extension  
**Justification**: Encapsulates object creation logic and makes it easy to add new file formats without modifying existing code  
**Code Usage**:
```java
// Factory automatically selects the right loader
QuestionLoader loader = QuestionLoaderFactory.getLoader(file);
List<Question> questions = loader.load(file);
```

### 2. Builder Pattern  
**Location**: `QuestionBuilder`  
**Purpose**: Constructs complex `Question` objects step by step with fluent interface  
**Justification**: Simplifies object creation with many optional parameters (category, value, text, answer, choices A-D)  
**Code Usage**:
```java
Question question = new QuestionBuilder()
    .category("Variables & Data Types")
    .value(100)
    .text("Which declares an int variable in C++?")
    .answer("A")
    .choiceA("int num;")
    .choiceB("float num;")
    .choiceC("num int;")
    .choiceD("integer num;")
    .build();
```

### 3. Strategy Pattern
**Location**: `ScoringStrategy` interface and `SimpleScoringStrategy` implementation  
**Purpose**: Enables different scoring algorithms with configurable penalty behavior  
**Justification**: Allows runtime selection of scoring behavior (penalty vs no-penalty modes) and makes it easy to add new scoring systems  
**Code Usage**:
```java
// Penalty mode: wrong answers deduct points
ScoringStrategy penaltyStrategy = new SimpleScoringStrategy(true);

// No-penalty mode: wrong answers score zero
ScoringStrategy noPenaltyStrategy = new SimpleScoringStrategy(false);

// Set strategy in game engine
gameEngine.setScoringStrategy(penaltyStrategy);
```

### 4. Singleton Pattern
**Location**: `GameEngine`, `EventLogger`  
**Purpose**: Ensures single instance of core components throughout application lifecycle  
**Justification**: Centralized control over game state and logging ensures consistency and prevents resource conflicts  
**Code Usage**:
```java
// Singleton instances
GameEngine engine = GameEngine.getInstance();
EventLogger logger = EventLogger.getInstance(logFile);
```

## SOLID Principles Application

### Single Responsibility Principle (SRP)
Each class has a single, well-defined responsibility:

- **`CsvQuestionLoader`**: Only handles CSV file parsing and question extraction
- **`ReportGenerator`**: Only handles report creation and formatting
- **`SimpleScoringStrategy`**: Only handles answer evaluation and scoring logic
- **`EventLogger`**: Only handles event recording and log file management

### Open/Closed Principle (OCP)
Systems are open for extension but closed for modification:

- **Extension Example**: New file formats (YAML, database) can be added by implementing `QuestionLoader` without modifying existing loaders
- **Extension Example**: New scoring strategies (timed scoring, difficulty-based) can be added by implementing `ScoringStrategy` without changing game engine
- **Extension Example**: New report formats (PDF, HTML) can be added without modifying existing report generators

### Liskov Substitution Principle (LSP)
All implementations can be substituted for their interfaces:

- All `QuestionLoader` implementations (`CsvQuestionLoader`, `JsonQuestionLoader`, `XmlQuestionLoader`) are interchangeable
- All `ScoringStrategy` implementations can be substituted without breaking game logic
- The factory pattern ensures the correct implementation is used while maintaining substitutability

### Interface Segregation Principle (ISP)
Small, focused interfaces that clients actually use:

- **`QuestionLoader`**: Single method `load(File)` - clean and focused
- **`ScoringStrategy`**: Single method `scoreForAnswer(...)` - minimal interface
- Clients only depend on methods they actually use, preventing interface pollution

### Dependency Inversion Principle (DIP)
High-level modules depend on abstractions, not concretions:

- **`GameEngine`** depends on `ScoringStrategy` interface, not concrete implementations
- **`Main`** class depends on `QuestionLoader` interface via factory
- **`ReportGenerator`** depends on `EventLogger` abstraction for optional logging
- This enables easy testing with mock implementations and flexible runtime configuration

## Class Relationships and Flow

### Core Game Flow
1. **Initialization**: `Main` → `GameEngine` (Singleton) + `EventLogger` (Singleton)
2. **Question Loading**: `QuestionLoaderFactory` → Appropriate `QuestionLoader` → `QuestionBuilder` → `Question` objects
3. **Gameplay**: `GameEngine` manages turn rotation, uses `ScoringStrategy` for evaluation
4. **Logging**: All actions flow through `EventLogger` for process mining
5. **Reporting**: `ReportGenerator` creates summary from `TurnRecord` history

### Key Data Flow
```
File → QuestionLoader → Question → GameEngine → ScoringStrategy → Player Score
                                 ↓
                         EventLogger (logs all actions)
                                 ↓
                         TurnRecord (stores history)
                                 ↓
                         ReportGenerator → Report File
```

## Implementation Benefits

### Maintainability
- Clear separation allows independent updates to parsing, scoring, or reporting
- Factory pattern localizes changes when adding new file formats
- Builder pattern simplifies complex object creation across the codebase

### Testability
```java
// Easy to test individual components
@Test
void testCsvLoader() {
    CsvQuestionLoader loader = new CsvQuestionLoader();
    List<Question> questions = loader.load(testFile);
    assertEquals(1, questions.size());
}

@Test  
void testScoringStrategy() {
    ScoringStrategy strategy = new SimpleScoringStrategy(true);
    int score = strategy.scoreForAnswer(player, question, "A");
    assertEquals(100, score);
}
```

### Extensibility
The architecture supports easy addition of:
- New question file formats
- Alternative scoring systems  
- Different report formats
- Additional game modes
- Enhanced logging capabilities

## Class Diagram
<img width="1197" height="1160" alt="COMP 3607 Diagrams-Project - Class Diagram drawio (2)" src="https://github.com/user-attachments/assets/11362ce7-a448-4555-96f6-dd96a7b4f0b1" />
