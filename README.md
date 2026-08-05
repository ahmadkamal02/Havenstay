## **HavenStay – Accommodation Finder Web Application**

HavenStay is a modern ReactJS-based web application designed to help users browse, explore, and book accommodations around the world. The platform focuses on clean UI/UX, responsive design, and a smooth user experience. Users can view property listings, check details, filter by country/type, book stays, and manage their profile. Logged-in users can also list new properties on the platform.

### **🚀 Live Demo**

🔗 https://havenstay-tawny.vercel.app/

### **📌 Features**

Fully responsive UI built with ReactJS + Tailwind CSS

Clean navigation using React Router DOM

Dynamic property details using URL parameters

Booking page with form handling

Login / Signup / Logout using localStorage session

Profile page with editable user information

List Property page (protected route)

Global property state with React Context API

Reusable components (Navbar, Footer, PropertyCard, Toast)

Fully deployed on Vercel

### **🔑 Key Code (Summaries)**

Layout Component

Wraps the entire application with a Navbar, Footer, and an <Outlet /> for page rendering.

MyPropertiesContext

Stores all default properties + new properties added by users. Accessible across all pages.

App Routing

Defines all routes, protected routes (Profile + List Property), and wraps everything with Layout and Providers.

Authentication

User data is stored in localStorage so the session persists across refresh.

### **🛠️ Technologies Used**

ReactJS

React Router DOM

Tailwind CSS

Lucide Icons

Vercel Deployment

Git & GitHub Version Control

### **📥 Installation & Setup**


# Navigate to project

cd havenstay

# Install dependencies

npm install

# Run development server

npm run dev

### **📌 Future Improvements**

Real backend for authentication(next part)

Database for properties(next part)

### **👥 Team Members**
Ahmad Loubani – 52030295

Alaa Sayadi – 52330077

Instructor: Dr. Abdul Rahman Sayed
Semester: Summer 2025–2026

### **Screenshots**

### 🏠 Homepage

![Homepage](./assets/Screenshot1.png)

### 🏘️ Properties Page

![Properties Page](./assets/Screenshot2.png)

### ℹ️ About Page

![About Page](./assets/Screenshot3.png)

### 📞 Contact Page

![Contact Page](./assets/Screenshot4.png)

### 🔐 Login Page

![Login Page](./assets/Screenshot5.png)

### 📝 Sign Up Page

![Sign Up Page](./assets/Screenshot6.png)

### 🔄 Reset Password Page

![Reset Password Page](./assets/Screenshot7.png)

### 👤 My Profile Page

![My Profile](./assets/Screenshot8.png)

### 🏡 Add Your Property Page

![List Your Place](./assets/Screenshot9.png)

### 🏘️ Property Detail Page

![Property Detail](./assets/Screenshot10.png)

### 📅 Booking Page

![Booking Page](./assets/Screenshot11.png)
