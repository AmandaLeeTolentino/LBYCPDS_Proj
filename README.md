# Campus Parking Guide & Reservation System
A Java, terminal-based parking guide and reservation program for the parking areas near DLSU-M.

## Main Menu
### Starting the program
1. Open the project in IntelliJ IDEA.
2. Set the run configuration's working directory to the project folder that contains `src` and `receipts`. The program reads its CSV files from `src/resources`.
3. Run `LoginRegistration.java` to display the Main Menu.

### Main Menu Dashboard
Type the number of your choice and press Enter.
1. Login
2. Register
3. Exit

### (1) Log in
1. Choose **1. Login**.
2. Enter your username and password.
3. A student is redirected to the Student Dashboard. An administrator is redirected to the Admin Dashboard.

### (2) Register an account
1. Choose **2. Register**.
2. Enter the username, display name, password, and then confirm the password.
3. Choose the role: STUDENT or ADMIN.
4. The account is saved and you return to the Main Menu.

### (3) Exit the program
1. Choose **3. Exit**.
2. The program closes.

---

## Student Menu
The Student Dashboard has four options.

### (1) DLSU Parking Status
1. Choose **1. DLSU Parking Status**.
2. Read the free slots, distance, rate type, fees, and notes for each area.
3. Press 1 to refresh the page, or 0 to go back.

### (2) Reservation Features
1. Choose **2. Reservation Features** to open the Reserve Parking menu:
    - a. Filter Category
    - b. Reserve Slot Directly
    - c. Edit Reservation Details
    - d. Cancel Reservation
    - e. Back to Student Menu

#### (A) Filter Category
1. Choose **1. Filter Category**.
2. Choose **Distance** to list the areas from nearest to farthest, or
3. Choose **Rate**, pick Fixed or Hourly, and read the list from cheapest to most expensive.
4. Type the number of the parking area you want, or 0 to go back.
5. Continue with the reservation steps below.

#### (B) Reserve Slot Directly
1. Choose **2. Reserve Slot Directly**.
2. Read the list of all parking areas.
3. Type the number of the parking area you want, or 0 to go back.
4. Continue with the reservation steps below.

**Reservation steps**
1. Enter the date in mm-dd-yyyy format, for example *12-25-2026*.
2. Enter the start time in 24-hour format, HH:mm, for example *14:30*. The date and time must be in the future.
3. Enter the duration in hours. It must be between 0.25 and 24 hours.
4. The program shows the slots of each floor in a grid.
5. Type the number of a free slot. If you pick a [RESERVED] slot, the program shows the time it is reserved for, and asks you to choose another.
6. Review the reservation details and the total fee, then confirm with Y, or N to cancel.
7. Enter the amount to pay. The program shows your change.
8. The program shows that your reservation is CONFIRMED. A receipt file is saved in the `receipts` folder as a txt file.

#### (C) Edit Reservation Details
1. Choose **3. Edit Reservation Details**.
2. Read your active reservations and type the Reservation ID you want to change.
3. Choose what to change: date and time, duration, slot, or location.
4. Review the updated details and fee.
5. Choose Save. If the new total is higher, pay the difference. If it is lower, confirm the refund. If the fee is the same, nothing is needed.
6. The reservation and receipt are updated, or
7. Choose Cancel Edit to keep the original reservation.

#### (D) Cancel Reservation
1. Choose **4. Cancel Reservation**.
2. Read your active reservations and type the Reservation ID.
3. Review the reservation and confirm with Y.
4. The reservation is marked CANCELED.

#### (E) Back to Student Menu
1. Choose **5** to return to the Student Dashboard.

### (3) Transaction History
1. Choose **3. Transaction History**.
2. Read the table of all your reservations, with their status and the total count.
3. Press Enter to go back.

### (4) Logout
1. Choose **4. Logout** to return to the Main Menu.

---

## Admin Menu
The Admin Dashboard has three options.

### (1) View Current Reserved Slots
1. Choose **1. View Current Reserved Slots**.
2. Enter the date (mm-dd-yyyy).
3. Enter a time (HH:mm), or just press Enter to see the whole day.
4. Read the reservations that start at or after that time, grouped by parking area. Each shows the slot, floor, time period, and duration.

### (2) View Statistics
1. Choose **2. View Statistics**, then one of these options:
    - a. Most Used Parking Summary: enter the date, then choose to rank by area, floor, or slot.
    - b. Average Parking Hours per Day: enter the date to see the average hours per reservation.
    - c. Peak Hours: enter the date to see the busiest/most reserved hours.
    - d. Total Earnings of the Day: enter the date to see that day's total earnings.
    - e. Back returns to the Admin Dashboard.

### (3) Logout
1. Choose **3. Logout** to return to the Main Menu.
