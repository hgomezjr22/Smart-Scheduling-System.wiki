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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-01.png`, App Data → User record)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-02.png`)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-03.png`)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-04_Manager.png`, `TC-04_Staff.png`)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-05.png`, App Data → Shift record)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-06.png`, App Data → `assigned_employee` field)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-07.png`)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-08.png`, App Data → Availability record)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-09.png`)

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

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-10_AppData.png`)

---

## TC-11 — Logout Ends Session

**Objective:** Verify logout ends the session and prevents dashboard access.

**Prerequisites:**
- Logged in as any user

**Steps:**
1. Click **Log Out**.
2. Attempt to access a dashboard directly (via URL or navigation).

**Expected Result:**
- User is logged out.
- User is redirected to login/index page.
- Dashboard does not load without authentication.

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-11.png`)

---

## TC-12 — Shift Status Display (Assigned vs Unassigned)

**Objective:** Verify shift status labels display correctly.

**Prerequisites:**
- At least one **Assigned** and one **Unassigned** shift exist

**Steps:**
1. Log in as **Manager**.
2. View the shift list/calendar.
3. Identify one assigned shift and one unassigned shift.
4. Confirm UI labels match each shift’s stored status.

**Expected Result:**
- Assigned shifts show **Assigned**.
- Unassigned shifts show **Unassigned**.
- Labels remain correct after refresh/navigation.

**Actual Result:** Pass / Fail  
**Evidence:** (ex: `TC-12.png`)
