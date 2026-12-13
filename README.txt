MOVIE BOOKING SYSTEM - C# CONNECTIVITY ONLY

1. Extract the ZIP and open Movie_Booking_System_ADV_GUI.slnx in Visual Studio.
2. Make sure your existing MOVIEBOOKING database is running on DESKTOP-2DEF58I.
3. Build > Rebuild Solution, then press F5.

Connection string in the six data-access forms:
@"data source =DESKTOP-2DEF58I;initial catalog=MOVIEBOOKING;integrated security =true"

The app expects your existing tables and columns:
Users(UserID, Username, Password)
Movie(MovieID, MovieName, Duration)
Shows(ShowID, MovieID, ShowDate, ShowTime)
Booking(BookingID, UserID, ShowID, SeatNo)
All primary key IDs are assumed to be IDENTITY columns. Related IDs are entered as needed.
No database setup file is provided. The app does not create or alter any database objects.
If you previously installed database rules, they remain active until you manage them yourself.

Admin: view, search, insert, update and delete all four tables.
Customer: register, log in, view/search movies and shows, book and cancel own tickets.
Main screen and UserChoice: navigation only; they do not need a database connection.
Select a grid row before updating/deleting; use valid related IDs for shows and bookings.

Code uses direct parameterized SQL, SqlConnection, SqlCommand, SqlDataAdapter,
DataTable, SqlDataReader, basic if/else and try/catch. No external libraries.
Basic username/seat checks are in the application; concurrent duplicate protection
and all database-level rules are the responsibility of the database owner.
Admin opens without authentication; password storage uses your existing plaintext schema.
For a classroom demo only. Requires .NET Framework 4.7.2 targeting pack and
Visual Studio .NET desktop development workload. Static checks only; run on Windows
with your own SQL Server to verify compilation and connectivity.
