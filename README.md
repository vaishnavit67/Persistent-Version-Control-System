# Persistent Version Control System

A Java-based desktop application that simulates the core functionality of a modern Version Control System using persistent data structures and custom repository management.

The project demonstrates how systems like Git internally manage:
- commits,
- branches,
- file tracking,
- snapshots,
- and historical version preservation.

Built with Java Swing and a custom Persistent Red-Black Tree implementation, the application provides an interactive environment for creating repositories, managing files, staging changes, and tracking version history through immutable snapshots.

---

## Features

- Repository initialization and management
- File creation, editing, and deletion
- Commit-based version tracking
- Staging area simulation
- Branch management
- Repository status monitoring
- Persistent snapshot preservation
- Interactive Java Swing GUI
- Git-inspired workflow simulation

---

## Persistent Data Structure Implementation

The core of the project is built around a custom **Persistent Red-Black Tree**.

Instead of modifying data directly, the system preserves previous versions by creating immutable snapshots using path-copying techniques. This allows historical repository states to remain accessible even after future modifications.

The implementation demonstrates:
- Persistent data structures
- Self-balancing trees
- Snapshot-based storage
- Version history management
- Efficient state preservation

---

## How the System Works

1. Initialize a repository
2. Create or modify files
3. Stage changes
4. Commit updates with messages
5. Preserve historical versions automatically

Each commit creates a new repository snapshot while retaining access to all previous states.

---

## Technical Concepts Demonstrated

- Persistent Data Structures
- Red-Black Trees
- Object-Oriented Programming
- Repository Design
- Version Control Systems
- File Metadata Tracking
- Serialization
- Java Swing GUI Development
- Event-Driven Programming
- Immutable Snapshots

---

## Tech Stack

- Java
- Java Swing
- Collections Framework
- Serializable API
- Custom Persistent Red-Black Tree
- File Handling & Metadata Management

---

## Project Structure

```text
Persistent Version Control System/
│
├── src/
│   └── vcs/
│       └── core/
│           ├── Main.java
│           ├── VCSDashboard.java
│           ├── VCSController.java
│           ├── FileVersionManager.java
│           └── PersistentRedBlackTree.java
│
├── bin/
├── .minigit/
├── README.md
└── editor_save.dat
```

---

## How to Run

### Prerequisites

- Java 11 or higher
- Any Java IDE (Eclipse, IntelliJ IDEA, VS Code)

---

### Compile

```bash
javac -d bin src/vcs/core/*.java
```

---

### Run

```bash
java -cp bin vcs.core.Main
```

---

## Educational Value

This project was developed to explore how version control systems internally manage repository states, historical snapshots, and file tracking using persistent data structures.

It provides practical understanding of:
- repository architecture,
- commit lifecycle management,
- persistent storage models,
- and immutable version preservation.

---

## Future Improvements

- Merge conflict handling
- Commit graph visualization
- Diff comparison engine
- Remote repository synchronization
- Advanced branch operations
- SHA-based commit hashing
- Command-line interface support

---

## License

This project was developed for educational purposes to demonstrate persistent data structures and custom version control system implementation in Java.