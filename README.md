# Breast Cancer Diagnosis Expert System

A rule-based expert system that suggests a breast cancer assessment and advice from selected symptoms.

## Features

- Users answer the symptom questions and get a result with advice
- Saved reports for each user
- Admins add diagnosis rules, results and advice
- Admins view users and all reports

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/Breast_Cancer_Identification.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `breast_cancer` and import `sql/breast_cancer.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/Breast_Cancer_Identification/`.

## Database tables

`diagnosis`, `login`, `report`, `state`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `user/` | User pages |

## Notes

- The system looks for an exact match between the answers and a rule in the `diagnosis` table.
- This is an educational project. It is not medical advice and must not replace a health professional.
