📝 Notes App – Android (Jetpack Compose + Room Database)

A simple Notes application built using Kotlin, Jetpack Compose, Room Database, and MVVM Architecture. The application allows users to create, view, edit, delete, and search notes. All notes are stored locally on the device using Room Database.

🚀 Features
Add Notes: Create notes with a title and body.
View Notes: Display all saved notes in a scrollable list.
Edit Notes: Update existing notes.
Delete Notes: Delete notes with a confirmation dialog.
Search Notes: Search notes by title or body.
Timestamp: Automatically store and display the date and time of each note.
Local Storage: Save notes persistently using Room Database.
Reactive UI: Automatically update the UI when database records change.

🛠️ Technologies Used
Kotlin
Android Studio
Jetpack Compose
Room Database
Kotlin Coroutines
Kotlin Flow and StateFlow
Android ViewModel
MVVM Architecture

🏗️ Database Architecture

This application follows the MVVM (Model-View-ViewModel) architecture with the Repository pattern.

The Room Database handles local data persistence, while the Repository provides an abstraction between the ViewModel and the DAO.

Architecture Diagram

             ┌──────────────────────┐
             │       UI Layer       │
             │   MainActivity.kt    │
             │   Jetpack Compose    │
             └──────────┬───────────┘
                        │
                        │ User Actions
                        ▼
             ┌──────────────────────┐
             │     ViewModel        │
             │  NotesViewModel.kt   │
             │                      │
             │  - StateFlow         │
             │  - Search Logic      │
             │  - CRUD Operations   │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │     Repository       │
             │  NoteRepository.kt   │
             │                      │
             │  - Insert             │
             │  - Update             │
             │  - Delete             │
             │  - Get Notes          │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │       DAO Layer      │
             │      NoteDao.kt      │
             │                      │
             │  - SQL Queries        │
             │  - Insert             │
             │  - Update             │
             │  - Delete             │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │    Room Database     │
             │   NoteDatabase.kt    │
             │                      │
             │     SQLite           │
             └──────────┬───────────┘
                        │
                        ▼
             ┌──────────────────────┐
             │     Note Entity      │
             │       Note.kt        │
             │                      │
             │  - id                │
             │  - title             │
             │  - body              │
             │  - timestamp         │
             └──────────────────────┘

📂 Project Structure

com.example.task_1
│
├── MainActivity.kt
│   └── UI and user interactions
│
├── Note.kt
│   └── Room Entity (Database Table)
│
├── NoteDao.kt
│   └── Database queries and operations
│
├── NoteDatabase.kt
│   └── Room Database configuration
│
├── NoteRepository.kt
│   └── Data access abstraction
│
└── NotesViewModel.kt
    └── UI state and business logic

🗄️ Database Implementation
1. Entity – Note.kt

The Note data class represents the notes table in the Room Database.

kotlin
@Entity(tableName = "notes")
data class Note(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    val title: String,
    val body: String,
    val timestamp: Long = System.currentTimeMillis()
)


Database fields:

Field	Data Type	Description
id	Long	Auto-generated primary key
title	String	Note title
body	String	Note description
timestamp	Long	Note creation or modification time

Each note has a unique ID, which is used to identify records during update and delete operations.

2. DAO – NoteDao.kt

DAO stands for Data Access Object. It defines the database operations that can be performed on the notes table.

kotlin
@Dao
interface NoteDao {

    @Query("SELECT * FROM notes ORDER BY timestamp DESC, id DESC")
    fun getAllNotes(): Flow<List<Note>>

    @Query("SELECT * FROM notes WHERE id = :id")
    fun getNoteById(id: Long): Flow<Note?>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertNote(note: Note)

    @Update
    suspend fun updateNote(note: Note)

    @Delete
    suspend fun deleteNote(note: Note)
}


DAO operations:

getAllNotes() – Retrieves all notes sorted by latest timestamp.
getNoteById() – Retrieves a specific note using its ID.
insertNote() – Inserts a new note.
updateNote() – Updates an existing note.
deleteNote() – Deletes a selected note.

Kotlin Flow is used to observe database changes reactively.

3. Database – NoteDatabase.kt

The NoteDatabase class creates and manages the Room Database instance.

kotlin
@Database(
    entities = [Note::class],
    version = 2,
    exportSchema = false
)
abstract class NoteDatabase : RoomDatabase() {

    abstract fun noteDao(): NoteDao

    companion object {
        @Volatile
        private var INSTANCE: NoteDatabase? = null

        fun getDatabase(context: Context): NoteDatabase {
            return INSTANCE ?: synchronized(this) {
                val instance = Room.databaseBuilder(
                    context.applicationContext,
                    NoteDatabase::class.java,
                    "note_database"
                )
                    .fallbackToDestructiveMigration(
                        dropAllTables = true
                    )
                    .build()

                INSTANCE = instance
                instance
            }
        }
    }
}


Important concepts:

@Database defines the database configuration.
entities specifies the database tables.
version represents the database schema version.
Room.databaseBuilder() creates the database.
@Volatile ensures visibility of the shared database instance across threads.
synchronized() prevents multiple instances from being created simultaneously.

Singleton Pattern: Only one database instance is maintained throughout the application.

Note: fallbackToDestructiveMigration() deletes existing database tables when a migration is unavailable. This is suitable for this learning project but should be replaced with proper migrations when preserving user data is important.

4. Repository – NoteRepository.kt

The Repository acts as an intermediary between the ViewModel and DAO.

kotlin
class NoteRepository(private val noteDao: NoteDao) {

    val allNotes: Flow<List<Note>> =
        noteDao.getAllNotes()

    fun getNoteById(id: Long): Flow<Note?> {
        return noteDao.getNoteById(id)
    }

    suspend fun insert(note: Note) {
        noteDao.insertNote(note)
    }

    suspend fun update(note: Note) {
        noteDao.updateNote(note)
    }

    suspend fun delete(note: Note) {
        noteDao.deleteNote(note)
    }
}


Responsibilities:

Provides a single data access point for the ViewModel.
Communicates with the DAO.
Handles insert, update, delete, and read operations.
Separates database logic from UI logic.
5. ViewModel – NotesViewModel.kt

The ViewModel manages UI-related data and communicates with the Repository.

It uses StateFlow to provide reactive data to the Compose UI.

Main responsibilities:

Initialize the database and repository.
Retrieve notes from the database.
Handle adding, editing, and deleting notes.
Manage search queries.
Filter notes based on title and body.
Update the UI automatically when database data changes.

Search implementation:

kotlin
notes = combine(
    repository.allNotes,
    _searchQuery
) { notesList, query ->

    if (query.isBlank()) {
        notesList
    } else {
        notesList.filter { note ->
            note.title.contains(query, ignoreCase = true) ||
            note.body.contains(query, ignoreCase = true)
        }
    }

}.stateIn(
    scope = viewModelScope,
    started = SharingStarted.WhileSubscribed(5000),
    initialValue = emptyList()
)


The combine() operator combines the database notes Flow with the search query StateFlow.

When the user enters a search query, notes are filtered by title and body without changing the original database records.

🔄 Data Flow
Adding a Note
User clicks the floating action button (+).
An input dialog appears.
User enters the title and body.
ViewModel receives the new note.
Repository calls the DAO insert function.
Room saves the note in the SQLite database.
Flow emits the updated notes list.
StateFlow updates the Compose UI automatically.
Editing a Note
User selects an existing note.
The note details appear in the edit dialog.
User modifies the title or body.
ViewModel calls the Repository update function.
DAO updates the existing database record.
The timestamp is refreshed.
The UI displays the updated note.
Deleting a Note
User clicks the delete icon.
A confirmation dialog appears.
User confirms deletion.
ViewModel calls the Repository delete function.
DAO deletes the selected note.
The updated list is emitted through Flow.
The UI automatically removes the deleted note.
Searching Notes
User enters text in the search field.
ViewModel updates _searchQuery.
combine() combines the query with the notes Flow.
Notes are filtered by title and body.
Compose displays the matching notes.

⚡ Reactive Database Updates

This application uses Kotlin Flow and StateFlow for reactive data handling.
Room Database
      │
      ▼
   DAO Flow
      │
      ▼
 Repository
      │
      ▼
 ViewModel
      │
      ▼
   StateFlow
      │
      ▼
collectAsStateWithLifecycle()
      │
      ▼
 Jetpack Compose UI


The collectAsStateWithLifecycle() function collects the StateFlow according to the lifecycle of the UI.

Whenever the database changes, the UI receives updated data automatically without manually refreshing the screen.

📦 Database Information
Property	Value
Database Name	note_database
Database Type	SQLite
Database Library	Room
Table Name	notes
Primary Key	id
Database Version	2
Architecture	MVVM + Repository
Data Storage	Local Device

🎯 Learning Outcomes

By developing this application, you can understand:

How to implement Room Database in Android.
How to create database entities using Kotlin data classes.
How to define DAO interfaces and SQL queries.
How to implement the Repository pattern.
How to use ViewModel with Jetpack Compose.
How to perform CRUD operations.
How to use Kotlin Coroutines and Flow.
How to manage reactive UI states using StateFlow.
How to implement real-time search functionality.
How to follow MVVM architecture in Android development.

🔮 Future Improvements
Add categories and note priorities.
Add dark mode.
Add note color customization.
Add note pinning.
Add sorting options.
Add cloud synchronization.
Add backup and restore functionality.

👨‍💻 Conclusion

This Notes App demonstrates how to build a modern Android application using Kotlin, Jetpack Compose, Room Database, and MVVM architecture.

The Repository pattern provides separation between the ViewModel and database operations, while Kotlin Flow and StateFlow ensure reactive data updates.

The application stores notes locally, making it a useful beginner-friendly project for understanding Android local database management and application architecture.
