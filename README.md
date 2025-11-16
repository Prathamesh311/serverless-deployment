# **Serverless Deployment**

This project demonstrates a complete **Serverless Architecture** using **Amazon DynamoDB, IAM, Lambda, API Gateway, and S3**.  
It performs simple employee data operations through REST API methods and hosts a frontend application on a **public S3 bucket**.

---


## 🔢 **Architecture Flow**

### **1️⃣ DynamoDB**
- Table Name: **employeeData**
- Primary Key: **employeeid**

### **2️⃣ IAM Role**
- Trusted Entity: **Lambda**
- Permissions: **DynamoDB**
- Attached to Lambda functions to allow secure database access.

### **3️⃣ Lambda Functions**
- **insertEmployeeData**
- **getEmployees**

These functions handle adding new employee data and retrieving existing employee records.

### **4️⃣ API Gateway**
- Methods: **GET**, **POST**
- CORS Enabled  
- Integrates directly with Lambda  
- Acts as the **Front Door** for accessing backend services

### **5️⃣ S3 Public Frontend**
- Hosts the static frontend application  
- S3 bucket is made public  
- Static website hosting enabled  

---

## 🌐 **How REST API Works**

RESTful API allows two computer systems to securely exchange information over the internet.  
Most business applications use APIs to communicate with internal and third-party applications.

### **Example Flow**
```
Client → API Gateway → Lambda → DynamoDB
```

### **API Gateway Provides**
- REST API  
- Proxy Requests  
- CRUD Operations  
- Fully Managed API Layer  
- Easy creation, publishing, monitoring, and securing APIs at scale  

---

## 📁 **Project Components**
- **Frontend:** index.html, script.js (hosted in S3)  
- **Backend:** Lambda Functions  
- **API Layer:** API Gateway  
- **Database:** DynamoDB  
- **Security:** IAM Role with DynamoDB Permissions  

---

## 🚀 **End-to-End Flow**
1. User accesses frontend hosted in **S3**  
2. Frontend sends GET/POST requests  
3. API Gateway receives request  
4. API Gateway triggers Lambda  
5. Lambda interacts with DynamoDB  
6. Response returns back to the user  

---

## ✔️ **Key Features**
- Fully Serverless  
- No servers to maintain  
- Scalable and cost-efficient  
- Easy to deploy  
- Clean and simple architecture  
