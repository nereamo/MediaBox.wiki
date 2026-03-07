# Authentication

This section explains how the authentication system works in the **MediaBox** application.

---

## Login Process

When the application starts, the login screen is displayed.

Instead of requesting an email address, the interface requires the user to enter:

- **Username**
- **Password**

The password field includes icons that allow users to:

- Show the password
- Hide the password

### Login button

To execute the login process, the interface does not use a traditional text button.

Instead, it provides an **icon of a person inside a circle** that acts as the login button.

When the user hovers the mouse over this icon:

- A visual hover effect is triggered
- A tooltip appears displaying the text **"login user"**

After clicking the icon and completing authentication successfully, the application automatically opens the **main application screen**.

---

## Remember Me

The application includes a **Remember me** option that allows the user to save their login information on the current device.

When this option is enabled:

- The application remembers the user
- The login process becomes faster on subsequent launches

---

## Exit / Closing the Application

Unlike many applications, MediaBox does not include a traditional **Logout option** in a menu such as *File → Logout*.

Instead, the interface provides an **Exit button** located at the top of the application window.

This button appears next to the **About button**.

When the user presses **Exit**, the application closes and the session ends.

At startup, the interface also displays a message indicating that the session is currently closed.
<img width="835" height="867" alt="Captura de pantalla 2026-03-07 211745" src="https://github.com/user-attachments/assets/6b885d31-e78d-4fe7-8833-55db70a508c1" />
