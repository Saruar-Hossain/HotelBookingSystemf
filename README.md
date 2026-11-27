# Hotel Booking System (Web Technologies Project)

This is a web-based **Hotel Booking System** made with **PHP, MySQL, HTML, CSS, and JavaScript** for the Web Technologies course at AIUB[cite: 4, 6, 9, 57]. Guests can search for rooms, book a stay, and manage their bookings, while admins can manage rooms, room types, bookings, and occupancy[cite: 6, 7].

## Main Features

* **Guest Login, Register, and Profile:** Users can sign up, log in, log out, and view or update their profile details[cite: 6, 9, 14, 21, 24].
* **Room Type and Room Management (Admin):** Admins can add, edit, and delete room types (with price, capacity, amenities, and images) and rooms (with floor, room number, and status)[cite: 6, 28, 30, 32, 34, 35].
* **Room Search and Booking (Guest):** Guests can pick check-in date, check-out date, and number of guests to find available rooms, calculate stay price, and place or cancel bookings[cite: 6, 94, 99, 108, 116, 119].
* **Booking Management and Admin Dashboard:** Admins can confirm bookings, check guests in or out, track room occupancy, check today's arrivals and departures, and view weekly revenue[cite: 6, 7, 113, 114, 115, 153, 154].

## Project Folders

* `Controller/` – Handles actions like login, room management, room search, booking, and profile updates[cite: 4, 9, 28, 109, 112]
* `Model/` – Connects with the database for users, rooms, room types, and bookings[cite: 4, 15, 40, 52, 127]
* `Views/` – Web pages and forms for login, profile, room search, booking, and admin panels[cite: 4, 17, 21, 55, 93]
* `CSS/` and `JS/` – Page styling and browser scripts (including AJAX requests and charts)[cite: 4, 57, 89, 147, 160]
* `config/` and `includes/` – Database connection setup and session/login checks[cite: 4, 9, 28, 144]
* `public/uploads/` – Uploaded room pictures[cite: 4, 35]

## How to Run Locally

1. Put the project folder inside your local PHP server folder (for example, `htdocs` in XAMPP).
2. Start **Apache** and **MySQL**, and create the database tables used by the models (`users`, `rooms`, `room_types`, and `bookings`)[cite: 15, 40, 52, 127].
3. Check the database settings in `config/DatabaseCon.php` so they match your local MySQL setup[cite: 28, 93].
4. Open the project in your browser through `http://localhost/...`[cite: 4, 35].
