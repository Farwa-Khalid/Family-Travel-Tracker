# 🌍 Family Travel Tracker  

A fun and interactive web application that allows families to track the countries **each family member** has visited. The app highlights visited countries on an interactive world map using **SVG paths** and stores input (country names) for every member.  

---

## 🚀 Features  
- ✅ Add family members and track their visited countries individually  
- ✅ Input country name and add it to a selected member’s visited list  
- ✅ Highlights visited countries on the world map (using ISO Alpha-2 codes, e.g., `US`, `IN`, `AE`)  
- ✅ Displays total count of visited countries per family member and overall family travel stats  
- ✅ Dynamic error message handling (if country not found or invalid)  

---

## 🛠️ Tech Stack  
- **Frontend:** HTML, CSS, JavaScript (SVG-based map)  
- **Backend:** Node.js + Express  
- **Templating Engine:** EJS  
- **Database:** PostgreSQL (for storing visited countries)  

---

## 📸 Screenshot  

![App Screenshot](./public/ss.png)

---
## 🗄️ Database Setup  

This project uses **PostgreSQL**.  

### 1. Create Database first by using reference file queries.sql
### 2. In table countries populate data  from a CSV file mentioned in project root folder
### 3. Setup your env file with your credentials 

---
🚀 Installation & Setup

# Clone repository
git clone https://github.com/Farwa-Khalid/Family-Travel-Tracker.git
cd 8.5 Family Travel Tracker

# Install dependencies
npm install

# Run the app
npm start


