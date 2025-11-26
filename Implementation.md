## Prerequisites
- **Java 21** or higher
- **Maven 3.6+**
- Git

## Installation & Setup

### 1. Clone and Build
```bash
git clone https://github.com/nielconstance2004/COMP3607JeopardyGameProject
cd COMP3607JeopardyGameProject
mvn clean compile
```

### 2. Project Structure
```
COMP3607JeopardyGameProject/
├── src/
│   ├── main/java/com/jeopardy/
│   │   ├── engine/           # Core game logic
│   │   ├── loaders/          # File parsing implementations  
│   │   ├── model/            # Data entities
│   │   ├── report/           # Report generation
│   │   ├── scoring/          # Scoring strategies
│   │   └── Main.java         # Application entry point
│   └── test/java/com/jeopardy/ # Comprehensive test suite
├── sample_game_CSV.csv       # Sample question data
├── sample_game_JSON.json     # Sample question data
├── sample_game_XML.xml       # Sample question data
└── pom.xml                   # Maven configuration
```

## Running the Application

### Console Mode
```bash
# Run directly with Maven
mvn exec:java -Dexec.mainClass="com.jeopardy.Main"

# Or build and run JAR
mvn clean package
java -jar target/jeopardy-game-1.0-SNAPSHOT.jar
```

### Interactive Game Flow
1. **Start Application**: Run `Main.java`
2. **Load Questions**: Enter path to CSV/JSON/XML file when prompted
3. **Add Players**: Enter 1-4 player names
4. **Gameplay**: Players take turns selecting categories and values
5. **Answer Questions**: Enter answers (letters A-D or full text)
6. **View Results**: Final scores and reports generated automatically

## File Format Specifications

### CSV Format
```csv
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
Variables & Data Types,100,Which declares an integer variable?,int num;,float num;,num int;,integer num;,A
Control Structures,200,Which loop runs at least once?,for,while,do-while,if,C
```

**Required Fields**:
- `Category`: Question category/topic
- `Value`: Point value (integer)
- `Question`: The question text
- `CorrectAnswer`: Correct answer (A/B/C/D or full text)

**Optional Fields**:
- `OptionA`, `OptionB`, `OptionC`, `OptionD`: Multiple choice options

### JSON Format
```json
[
  {
    "Category": "Variables & Data Types",
    "Value": 100,
    "Question": "Which declares an integer variable?",
    "Options": {
      "A": "int num;",
      "B": "float num;", 
      "C": "num int;",
      "D": "integer num;"
    },
    "CorrectAnswer": "A"
  }
]
```

**Structure**:
- Root element: Array of question objects
- Each question has required fields: `Category`, `Value`, `Question`, `CorrectAnswer`
- Optional: `Options` object with A-D choices

### XML Format
```xml
<JeopardyQuestions>
  <QuestionItem>
    <Category>Variables &amp; Data Types</Category>
    <Value>100</Value>
    <QuestionText>Which declares an integer variable?</QuestionText>
    <Options>
      <OptionA>int num;</OptionA>
      <OptionB>float num;</OptionB>
      <OptionC>num int;</OptionC>
      <OptionD>integer num;</OptionD>
    </Options>
    <CorrectAnswer>A</CorrectAnswer>
  </QuestionItem>
</JeopardyQuestions>
```

**Supported Structures**:
- Root: `<JeopardyQuestions>` containing `<QuestionItem>` elements
- Alternative: Root list of `<question>` elements
- Flexible parsing handles various XML structures

## Configuration

### Game Settings
- **Maximum Players**: 4
- **Supported File Formats**: CSV, JSON, XML
- **Scoring Modes**: Penalty (wrong answers deduct points) or No-penalty
- **Output Files**: 
  - `game_event_log.csv` - Process mining log
  - `sample_game_report.txt` - Game summary report

### Answer Input Options
- **Single Letter**: A, B, C, or D
- **Full Text**: Exact match of choice text
- **Case Insensitive**: All comparisons ignore case
- **Flexible Matching**: Accepts both letter codes and full answers

### Build Configuration (pom.xml)
```xml
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.3</version>
  </dependency>
  <dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>2.15.2</version>
  </dependency>
  <dependency>
    <groupId>com.fasterxml.jackson.dataformat</groupId>
    <artifactId>jackson-dataformat-xml</artifactId>
    <version>2.15.2</version>
  </dependency>
</dependencies>
```

## Sample Usage

### Using Provided Sample Files
```bash
# Run with sample CSV file
mvn exec:java -Dexec.mainClass="com.jeopardy.Main"
# When prompted, enter: sample_game_CSV.csv

# Run with sample JSON file  
mvn exec:java -Dexec.mainClass="com.jeopardy.Main"
# When prompted, enter: sample_game_JSON.json

# Run with sample XML file
mvn exec:java -Dexec.mainClass="com.jeopardy.Main"
# When prompted, enter: sample_game_XML.xml
```