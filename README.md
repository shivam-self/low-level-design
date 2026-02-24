📄 Document Editor – Low Level Design (Java)
📌 Overview

This project is a simple Document Editor system built in Java to understand Low-Level Design (LLD) concepts including:

Abstraction

Polymorphism

Encapsulation

Separation of Responsibilities

Dependency Injection

Open-Closed Principle

The system allows:

Adding Text elements

Adding Image elements

Rendering a document

Saving the document using different persistence strategies

🏗️ Architecture Overview
Main
  ↓
DocumentEditor
  ↓
Document
  ↓
DocumentElement (abstract)
    ├── TextElement
    └── ImageElement

Persistence (abstract)
    └── FileStorage
🧠 Design Principles Used
1️⃣ Single Responsibility Principle

DocumentElement → Responsible for rendering itself.

Document → Manages list of elements.

DocumentEditor → Orchestrates operations.

Persistence → Handles saving logic.

2️⃣ Open-Closed Principle

New element types can be added without modifying existing code.

Example:

class VideoElement extends DocumentElement

No changes required in Document.

3️⃣ Polymorphism

Instead of:

if(type == "text") { ... }

We use:

element.render();

Runtime decides which implementation to call.

📦 Project Structure
DocumentEditor.java
Document.java
DocumentElement.java
TextElement.java
ImageElement.java
Persistence.java
FileStorage.java
Main.java
🔧 How It Works
Adding Elements
editor.addText("Hello World");
editor.addImage("photo.png");

Internally:

A new TextElement or ImageElement is created.

It is added to the Document.

Rendering Document
editor.render();

Flow:

Document.render() loops over elements.

Calls element.render().

Uses StringBuilder to build final output.

Saving Document
editor.save();

Persistence strategy is injected:

Persistence storage = new FileStorage();

You can replace it with another implementation (e.g., DBStorage).

🚀 Example Output
Hello World
[Image: photo.png]
Second Line
🧪 Concepts Practiced

Abstract classes

Method overriding

Constructor chaining (super)

Dynamic dispatch

Encapsulation

Dependency Injection

Defensive programming

🔮 Future Improvements

Add VideoElement

Add Undo / Redo functionality

Add Version History

Add Database storage implementation

Add HTML rendering strategy

Add Multiple Documents support

🎯 Purpose of This Project

This project was built to:

Understand Low-Level Design from scratch

Move beyond CRUD-style coding

Learn how to structure scalable systems

Practice clean object-oriented design
