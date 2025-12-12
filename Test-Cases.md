# ✅ Test Cases — Smart Scheduling System (Bubble.io MVP)

## Conventions
- **Status:** Pass / Fail
- **Evidence:** Screenshot filename (ex: `TC-05.png`) or Bubble **App Data** proof

---

## TC-01 — User Account Creation (Sign Up)

**Objective:** Verify new users can successfully create an account.

**Prerequisites:**
- User email does **not** already exist in the database.

**Steps:**
1. Navigate to the **Index** page.
2. Click **Need an account? Sign up.**
3. Enter **Full Name**.
4. Enter **Phone**.
5. (Optional) Enter **Job Position**.
6. Select a **Role** (Manager or Staff).
7. Enter a valid **Email**.
8. Enter a **Password**.
9. Click **Sign Up**.

**Expected Result:**
- A new user record is created in the database.
- User is automatically logged in.
- User is routed to the correct dashboard based on role.

**Actual Result:** **Pass   **
**Evidence:**
<img width="549" height="567" alt="Screenshot 2025-12-12 150944" src="https://github.com/user-attachments/assets/16947c3a-de46-4d5e-8f23-49f0ce614eda" />

---

## TC-02 — User Login (Valid Credentials)

**Objective:** Verify existing users can log in successfully and reach the correct dashboard.

**Prerequisites:**
- A user account already exists.

**Steps:**
1. Navigate to the **Index** page.
2. Enter valid **Email** and **Password**.
3. Click **Log In**.

**Expected Result:**
- User is authenticated and logged in.
- User is routed to the correct dashboard (Manager → Manager Dashboard, Staff → Staff Dashboard).

**Actual Result:**  **Fail  **
**Evidence:** 

---

## TC-03 — User Login (Invalid Password)

**Objective:** Verify the system blocks login with incorrect credentials.

**Prerequisites:**
- A user account exists with a known email.

**Steps:**
1. Navigate to the **Index** page.
2. Enter correct **Email** and an incorrect **Password**.
3. Click **Log In**.

**Expected Result:**
- User is **not** logged in.
- An error appears or login fails without redirect.
- User remains on the login page.

**Actual Result:** **Pass **
**Evidence:** 
<img width="545" height="460" alt="image" src="https://github.com/user-attachments/assets/066cba31-5b45-4d60-b3eb-cb0e997acf3d" />

---

## TC-04 — Role-Based Access Routing (Manager vs Staff)

**Objective:** Verify the user role controls which dashboard is shown.

**Prerequisites:**
- Two test accounts exist: one **Manager**, one **Staff**.

**Steps:**
1. Log in as **Manager**.
2. Confirm landing page is **Manager Dashboard**.
3. Log out.
4. Log in as **Staff**.
5. Confirm landing page is **Staff Dashboard**.

**Expected Result:**
- Manager routes to Manager dashboard.
- Staff routes to Staff dashboard.
- Users cannot access the wrong dashboard.

**Actual Result:** **Pass **
**Evidence:** 
<img width="1886" height="806" alt="image" src="https://github.com/user-attachments/assets/5d3e2fe1-8d5a-4435-876d-c19d0443a57a" />
 , <img width="1372" height="584" alt="image" src="https://github.com/user-attachments/assets/ae2ee2e9-c5e6-46ca-9067-48f4047c79a8" />

---

## TC-05 — Manager Creates a New Shift (Unassigned)

**Objective:** Verify a Manager can create a shift that appears as **Unassigned**.

**Prerequisites:**
- Logged in as a **Manager**.

**Steps:**
1. Navigate to **Manager Dashboard**.
2. Click **Create Shift** (or open create popup/form).
3. Select a **Date**.
4. Select **Start Time** and **End Time**.
5. Enter **Position** (if used).
6. Leave **Assigned Employee** empty (if allowed).
7. Click **Save/Create**.

**Expected Result:**
- New Shift record is created.
- Status is **Unassigned**.
- Shift appears in the Manager’s shift list/calendar.

**Actual Result:** **Pass **
**Evidence:** <img width="1886" height="806" alt="image" src="https://github.com/user-attachments/assets/ae46344f-3716-4139-991e-739a98a33fbc" />
<img width="1242" height="23" alt="image" src="https://github.com/user-attachments/assets/4b65e43d-bbbb-4c88-8529-ed9da7fc337d" />


---

## TC-06 — Manager Assigns a Staff Member to a Shift

**Objective:** Verify a Manager can assign a staff user to an existing shift.

**Prerequisites:**
- Logged in as **Manager**
- At least one **Staff** user exists
- At least one **Unassigned** shift exists

**Steps:**
1. On **Manager Dashboard**, locate an **Unassigned** shift.
2. Click **Assign/Edit** for the shift.
3. Select a staff member from the dropdown.
4. Click **Save/Update**.

**Expected Result:**
- Shift record updates with the assigned staff member.
- Shift status updates to **Assigned**.
- Assigned employee name is visible (if displayed).

**Actual Result:** **Pass   **
**Evidence:** <img width="1886" height="806" alt="image" src="https://github.com/user-attachments/assets/1ae7398d-0de9-4204-99be-38a26ef501ea" />

---

## TC-07 — Staff Views Assigned Shifts

**Objective:** Verify staff can see their assigned shifts on the Staff Dashboard.

**Prerequisites:**
- A shift is assigned to the logged-in staff user.

**Steps:**
1. Log in as the **Staff** user.
2. Navigate to **Staff Dashboard**.
3. Locate the schedule list/calendar.

**Expected Result:**
- Staff can see assigned shift(s) matching their account.
- Shift shows correct date/time (and position if applicable).

**Actual Result:** **Pass  **
**Evidence:** <img width="1371" height="609" alt="image" src="https://github.com/user-attachments/assets/68e96458-f180-47b3-b4ba-4f4edc4d7354" />

---

## TC-08 — Staff Submits Availability (Create)

**Objective:** Verify staff can submit availability and it saves correctly.

**Prerequisites:**
- Logged in as **Staff**
- Staff Availability page is accessible

**Steps:**
1. Navigate to **Staff Availability** page.
2. Select a **Day** (or date).
3. Select **Start Time** and **End Time**.
4. Set **Recurring** = yes/no (if applicable).
5. Click **Save/Submit Availability**.

**Expected Result:**
- Availability record is created and linked to the staff user.
- Entry appears in the availability list/repeating group.

**Actual Result:** **Pass  **
**Evidence:** <img width="1386" height="647" alt="image" src="https://github.com/user-attachments/assets/ffc9ca40-9126-4c5e-a26a-6d886fb9973b" />
---

## TC-09 — Staff Updates Existing Availability (Edit)

**Objective:** Verify staff can edit an existing availability entry.

**Prerequisites:**
- Logged in as **Staff**
- At least one availability record exists for this staff user

**Steps:**
1. Navigate to **Staff Availability** page.
2. Locate an existing availability entry.
3. Click **Edit**.
4. Change start/end time (or day).
5. Click **Save/Update**.

**Expected Result:**
- Availability record updates correctly (no duplicate unless designed).
- Updated values display in the UI.

**Actual Result:** **Pass **
**Evidence:** <img width="1476" height="681" alt="image" src="https://github.com/user-attachments/assets/3fe9c622-38bd-44e1-b24b-4b4b315603a5" />

---

## TC-10 — Data Integrity Check (Shift links to correct User)

**Objective:** Verify assigned shifts store the correct user reference.

**Prerequisites:**
- A shift is assigned to a staff user

**Steps:**
1. Log in as **Manager**.
2. Assign a staff member to a shift (or use an existing assigned shift).
3. Open Bubble **App Data** → Shift table/type.
4. Confirm `assigned_employee` matches the selected staff user.

**Expected Result:**
- `assigned_employee` references the correct staff user.
- UI display matches stored data.

**Actual Result:** **Pass **
**Evidence:** <img width="1310" height="20" alt="image" src="https://github.com/user-attachments/assets/34653dee-54f0-41cc-a7f4-ddcb2069124e" />

_Screenshot confirms the staff user successfully saved availability and the updated time entries are immediately displayed on the Staff Availability page._
---


