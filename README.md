# 📦 StoreSpring — Product Management with Image Uploads (Spring Boot)

## 🚀 Overview
StoreSpring is a Spring Boot MVC application that provides **full CRUD functionality** for products, including **secure image uploads, edits, and deletions**.

## ✨ Features
- **Create Product** 🆕
  - Validates if an image is uploaded
  - Stores image with a unique timestamp-based filename
  - Automatically creates `public/images` folder if missing

- **Edit Product** ✏️
  - Updates product details
  - Replaces old image and deletes it from storage

- **Delete Product** ❌
  - Deletes both the product record and its image

- **List Products** 📜
  - Displays products sorted by newest first

## 🛠 Tech Stack
- **Spring Boot MVC**
- **Thymeleaf Templates**
- **Jakarta Validation**
- **MultipartFile** for file uploads
- **Java NIO Files & Paths** for file operations

## 📂 Image Storage Structure

## 💡 Key Learning
- Validate file inputs before saving
- Remove unused files to prevent clutter
- Use timestamps to ensure unique file names



## 📌 Repo
[GitHub - StoreSpring](https://github.com/bibekpandey0521/StoreSpring)
