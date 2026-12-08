# 🛍️ AI-Powered E-Commerce Dress Shopping Website

\<p align="center">   \<b>A Full Stack Web Application for Online Dress Shopping\</b> \</p>

## 📌 Project Overview

The **AI-Powered E-Commerce Dress Shopping Website** is a full-stack web application designed to provide customers with a convenient, secure, and user-friendly online shopping experience.

This platform allows users to explore different dress collections, search for products, view detailed product information, add products to their shopping cart, and place orders online.

It also provides an admin dashboard to manage products, categories, and customer orders efficiently.

The application is developed using Python Flask for backend development, MongoDB Atlas for database management, and HTML, CSS, JavaScript, and Bootstrap for frontend development.

## 🎯 Project Objectives

- To develop an online platform for purchasing dresses.
- To provide a simple and user-friendly shopping interface.
- To implement secure user authentication.
- To manage products and orders efficiently.
- To provide a responsive design for different devices.
- To explore AI-based product recommendations and chatbot integration.

## 🚀 Key Features

### 👤 User Module

- User Registration.
- Secure User Login and Logout.
- Browse available dress collections.
- Search for dresses.
- View product details and prices.
- Add products to the shopping cart.
- Update or remove cart items.
- Place orders.
- View order history.

### 🔐 Admin Module

- Admin Login.
- Admin Dashboard.
- Add new products.
- Update existing products.
- Delete products.
- Upload product images.
- Manage product information.
- View customer orders.
- Monitor shopping activities.

### 🤖 AI Features

- AI-powered chatbot integration (planned, if not yet implemented).
- Personalized dress recommendations (future enhancement).
- Intelligent product search (future enhancement).

## 🛠️ Technologies Used

### Frontend Technologies

- **HTML5** – Creates the structure of web pages.
- **CSS3** – Provides styling and layouts.
- **JavaScript** – Adds interactive functionality.
- **Bootstrap** – Creates responsive user interfaces.

### Backend Technologies

- **Python** – Main programming language.
- **Flask** – Backend web framework.
- **Werkzeug** – Handles secure file uploads.
- **Bcrypt** – Supports secure password hashing.

### Database

- **MongoDB Atlas** – Cloud-based NoSQL database.
- **Flask-PyMongo** – Connects Flask with MongoDB.

### Development Tools

- Visual Studio Code
- Git
- GitHub
- Docker
- Railway (deployment)

## 🏗️ System Architecture

The application follows a client-server architecture.

1. **User Interface:** Users interact with the application through web pages.
2. **Frontend:** HTML, CSS, Bootstrap, and JavaScript display the content.
3. **Backend:** Flask handles user requests and application logic.
4. **Database:** MongoDB stores user, product, and order information.
5. **Authentication:** Secure password hashing protects user credentials.

## 📂 Project Structure

```text
Shopping-Dress/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── .gitignore
│
├── static/
│   ├── css/
│   ├── js/
│   └── uploads/
│
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── cart.html
│   ├── product_detail.html
│   ├── orders.html
│   └── admin_dashboard.html
│
└── README.md
```

*Note: The structure above is an example. Adjust it to match your actual project files.*

## ⚙️ Installation and Setup

Follow these steps to run the project on your local system.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd Shopping-Dress
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Required Packages

```bash
pip install -r requirements.txt
```

### Step 5: Configure MongoDB

- Create a MongoDB Atlas account.
- Create a database.
- Configure your MongoDB connection string.
- Store the connection string securely using environment variables.
- Never upload passwords or secret keys to GitHub.

### Step 6: Run the Application

```bash
python app.py
```

### Step 7: Open in Browser

```text
http://127.0.0.1:5000/
```

## 🗄️ Database Details

The application uses MongoDB Atlas to store and manage application data.

Example collections:

| Collection | Purpose                     |
| ---------- | --------------------------- |
| Users      | Stores user information     |
| Products   | Stores dress details        |
| Orders     | Stores customer orders      |
| Categories | Organizes dress collections |

*Actual collection names may differ depending on implementation.*

## 🔒 Security Features

- Secure user authentication.
- Password hashing using Bcrypt.
- Input validation.
- Secure file upload handling.
- Environment variables for sensitive configuration.
- Admin access control.

## 📱 Responsive Design

The application is designed to provide a user-friendly shopping experience across desktop, tablet, and mobile screens using responsive frontend technologies.

## 🔮 Future Enhancements

- AI-powered shopping chatbot.
- Personalized product recommendations.
- Online payment gateway integration.
- Wishlist functionality.
- Product ratings and reviews.
- Email notifications.
- Order tracking.
- Advanced product filtering.

## 💡 Advantages

- Easy online dress shopping.
- Saves customers' time.
- Simple product navigation.
- Secure user authentication.
- Efficient product management.
- Centralized order management.
- Easy access from different devices.

## 🎓 Project Information

**Project Title:** AI-Powered E-Commerce Dress Shopping Website

**Project Domain:** Full Stack Web Development

**Project Type:** Web Application

**Developer:** Rithika K.R

**Education:** Final-Year Computer Science Student

## 👩‍💻 Author

**Rithika K.R**

- GitHub: Add your GitHub profile URL
- LinkedIn: Add your LinkedIn profile URL
- Email: Add your professional email address

---

⭐ If you find this project interesting, feel free to explore the repository!

**Thank you for visiting my project!** ❤️
