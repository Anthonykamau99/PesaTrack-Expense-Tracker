**PesaTrack
Student Expense & Budget Tracker

PesaTrack is an offline-first Android application that helps university students track daily expenses, set monthly budgets, and build better financial habits.

**Problem
Many university students receive limited monthly allowances but have no reliable way to monitor their spending. Most rely on memory or notebooks, which often leads to overspending before the end of the month.

**PesaTrack solves this by giving students a simple digital tool to:
Set a monthly budget (KES)
Record and categorise every expense
See remaining balance in real time
Receive daily spending reminders
Access practical financial literacy tips

**Features
Monthly Budgeting – Set and update a monthly spending limit
Expense Tracking – Full Create, Read, Update, and Delete (CRUD)
Categories – Food, Transport, Entertainment, Shopping, Airtime & Data, Other
Live Dashboard – Total spent, remaining balance, percentage used, recent transactions, and category summary
Expense History – Scrollable list with edit and delete options
Financial Literacy Tips – Short, practical money-management advice
Daily Reminder – WorkManager notification that runs even when the app is closed
Bottom Navigation – Persistent navigation between Home, History, Budget, and Tips
Light / Dark Mode – Theme toggle with saved preference

**Tech Stack
Area	Technology
Language	Kotlin
UI	XML + ViewBinding + Material Design
Architecture	MVVM
Database	Room (SQLite)
Async	Kotlin Coroutines
Background Work	WorkManager
Min SDK	26
Target SDK	35

**Architecture
UI Layer (MainActivity + Fragments)
        ↓
ViewModel (Dashboard / Expense / Budget)
        ↓
Repository (ExpenseRepository)
        ↓
Room Database (Entities + DAOs)
Data flow example (adding an expense):

User fills the form → validation runs
ExpenseViewModel.insert() is called
Repository passes the data to ExpenseDao
Room saves the record
LiveData notifies observers
Home and History screens update automatically

**Project Structure
com.pesatrack
├── data
│   ├── local          # Room entities, DAOs, AppDatabase
│   └── repository     # ExpenseRepository
├── ui
│   ├── main           # MainActivity + Bottom Navigation
│   ├── dashboard      # Home screen
│   ├── expense        # Add/Edit + History + Adapter
│   ├── budget         # Budget screen
│   └── tips           # Financial literacy tips
├── util               # ReminderScheduler
└── worker             # BudgetReminderWorker

**Key Technical Decisions
Offline-first – All data is stored locally with Room so the app works without internet
Single source of truth – Repository mediates between ViewModels and the database
LiveData – UI updates automatically when data changes
WorkManager – Reliable daily reminders that survive app closure and device restarts
Bottom Navigation + Fragments – Modern, persistent navigation across main screen
