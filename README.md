🃏 About This Project
This project is a desktop-based implementation of the classic casino card game, Blackjack (21). Built as a native Windows application using the WPF 
(Windows Presentation Foundation) framework and .NET 8 , it combines a clean user interface with a robust, object-oriented backend codebase. 
The application is designed to handle core card game mechanics, player decisions, and UI state updates smoothly. 


🎮 Current Features
•	Interactive UI: A dedicated gameplay window featuring essential control buttons like Hit and Stand to drive player actions. 
•	Event-Driven Architecture: Code-behind logic that safely captures user inputs (such as clicking "Hit") and triggers responsive UI alerts. 
•	Object-Oriented Foundation: Structured data models for game elements, including a dedicated Card class to track suits and ranks.
•	Modern .NET Stack: Leveraging the performance and safety improvements of .NET 8 and C# 12. 
🛠️ Architecture & Project Structure
The project is cleanly decoupled across multiple files to ensure long-term maintainability:
•	MainWindow.xaml / MainWindow.xaml.cs: Handles the visual presentation layer (XAML) and user interaction event handlers (C#). 
•	Card.cs: A dedicated structural class representing individual playing cards, including properties for their suite and numerical rank.
•	Blackjack.cs: The core game state manager engineered to handle dealer rules, deck shuffling, and score calculations.


🚀 Future Roadmap
The repository is structured to easily support upcoming features, including:
•	[ ] Completing the GetBlackjackValue() evaluation algorithm.
•	[ ] Coding the automated dealer AI sequence.
•	[ ] Implementing a visual deck rendering system for dealt cards.
•	[ ] Adding player chip tracking and a betting system.
