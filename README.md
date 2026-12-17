# Dungeon Escape 🏰

Dungeon Escape is a Java-based GUI game where the player explores a dungeon, encounters monsters, collects items, and tries to survive and escape.
This project was developed using Java Swing and demonstrates object-oriented programming and event-driven design.

---

## 🎮 Features

* 🧭 20x20 dungeon grid system
* ⚔️ Combat system (attack or flee)
* 👾 Random monster encounters
* 🎒 Item collection and usage
* 📊 Player stats (health, attack, defense)
* 🖥️ Interactive GUI built with Java Swing

---

## 🛠️ Tech Stack

* Java
* Java Swing (GUI Framework)
* Object-Oriented Programming (OOP)

---

## 📂 Project Structure

```
src/DungeonEscape/
│
├── DungeonEscapeMain.java   # Entry point of the application
├── GameController.java      # Handles game logic
├── GameFrame.java           # GUI interface using Swing
├── GameState.java           # Maintains game state
├── Player.java              # Player model and stats
├── Monster.java             # Monster logic and attributes
├── Item.java                # Item system
├── DungeonMap.java          # Map and grid handling
```

---

## ▶️ How to Run

Compile and launch the Swing game with JDK 17 or newer from the repository root:

```text
javac -d out src/DungeonEscape/*.java
java -cp out DungeonEscape.DungeonEscapeMain
```

The game needs a graphical desktop. You can also import the repository as an Eclipse project and run `DungeonEscapeMain`.

---

## 🚀 Future Improvements

* Add sound effects and background music
* Improve UI/UX design
* Introduce levels and difficulty progression
* Save and load game functionality
* Enhance monster AI

---

## 📌 Notes

This project was built as part of first-year coursework to practice Java programming, GUI development, and game logic implementation.
