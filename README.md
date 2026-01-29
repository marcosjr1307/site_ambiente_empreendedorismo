# Institutional Website – Ambiente de Empreendedorismo e Inovação (UNESP)

## 📌 Project Context
This site was developed as part of a **university extension project** for the **Ambiente de Empreendedorismo e Inovação da UNESP***
The main objective was to create a modern, responsive, and functional institutional plataform focused on disseminanting initiatives, projects, and information related to innovation and entrepreneurship within the university.

The project involved addressing real-world needs, organizing fucntionalities, and delivering a solution applicable within an institutional context.

---

## 🚀 Technologies Used
The website devolpment utilized the following technologies and tools:

- **Next.js** – React framework for modern web application
- **React** – building dynamic interfaces
- **API Routes (Next.js)** – creating backend endpoints
- **JavaScript** – application logic and APIs
- **Prisma ORM** – database modeling and access
- **MySQL** – relational database
- **Tailwind CSS** – interface styling and responsiveness

---

## ⚙️ Features
- Responsive institutional interface
- Frontend and backend integration
- Consumption of internal APIs
- Pages for viewing, creating, and editing content
- Login/registrations system


---

## 💻 How to run the project

### 1. Clone the repository
Clone the repository to your computer:

``` 
git clone https://github.com/marcosjr1307/site_ambiente_empreendedorismo.git
```

### 2. Access the porject dyrectory: 
Open the terminal in the folder: site_ambiente_empreendedorismo/ambiente-empreendedorismo

### 3. Create a .env file
Create a .env file in the porject root and add:
```
DATABASE_URL="mysql://USER:PASSWORD@localhost:3306/DATABASE_NAME"
JWT_SECRET="YOUR_JWT_SECRET_KEY"
````

### 4. Run the database schema (Prisma)
Execute the command below to create the tables in the database:
```
npx prisma migrate dev
```

### 5. Populate the initial database (Seed)
To insert some example data:
```
npx prisma db seed
```

### 6. Special routes (ADMIN)
Users with the ADMIN role in the database can access restricted routes, such as:
```
/news/create
/news/edit/1
```
⚠️ Routes to create and edit website content can only be accessed by users with the ADMIN role 

### 7. Start the development server: 
```
npm run dev
```

### 8. Visualization
The application will be available at:
```
http://localhost:3000/
```

---

## 🗂️ Database structure
<img width="718" height="550" alt="image_banco" src="https://github.com/user-attachments/assets/285fd773-22e5-4935-bca8-532244f99814" />

---

## 🖼️ Website images
Some images from the site

<div align="left">
    
 **Home Page** <br>

<img width="700" alt="image" src="https://github.com/user-attachments/assets/b0ecba52-29c6-4c9b-b570-3dc51a5fc47a" />

</div>

<div align="right">
    
 **Entrepreneurship Page** <br>

<img width="700" alt="image" src="https://github.com/user-attachments/assets/8119c2d8-2c88-4624-8735-50d74a032ab6" />

</div>

<div align="left">
    
 **Login Page** <br>

<img width="700" alt="image" src="https://github.com/user-attachments/assets/193bd9a4-a060-4edd-b9c8-40669ff9a709" />

</div>

---

<div align="center">

  **I hope you guys enojoyed the project and that it can be useful for you! If you have any questions or difficulties, message me.❤️**

</div>



