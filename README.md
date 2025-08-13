# 🛒 StoreSpring

A Spring Boot + Thymeleaf project for managing products with image uploads, validation, and CRUD operations.

---

## 📅 Progress Log

| Day  | Description |
|------|-------------|
| 42   | Revised and refactored `ProductsController` to handle image upload, validation, and product creation |

---

## 🚀 Features Implemented (Day 42)
- **Image Upload Handling**
  - Validates if an image is provided before saving.
  - Uses `BindingResult` and `FieldError` for form error handling.
  - Generates **timestamp-based unique filenames** to prevent overwriting.
  - Automatically creates the upload folder (`public/images/`) if it doesn’t exist.
- **Product Listing**
  - Displays products sorted by **ID in descending order**.
- **Form Handling**
  - Uses `ProductDto` for clean separation between entity and form data.
- **CRUD Support**
  - Create new products with associated images.
  - Redirects to product list after creation.

---

## 🛠 Tech Stack
- **Java 17**
- **Spring Boot**
- **Spring Data JPA**
- **Thymeleaf**
- **MySQL**
- **Maven**

---

## 📂 Folder Structure (Relevant Parts)
