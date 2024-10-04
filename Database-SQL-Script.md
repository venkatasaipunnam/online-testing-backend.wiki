# MySQL Database Setup

Execute the bellow SQL code one by one to set up the database in local.

## Table of Contents
1. [Create Database Schema](#create-database-schema)
2. [Use Database Schema](#use-database-schema)
3. [Create User Type Table](#create-table-user_type)
4. [Modifying Data](#modifying-data)
5. [Data Types and Constraints](#data-types-and-constraints)
6. [Joins and Relationships](#joins-and-relationships)
7. [Aggregation and Grouping](#aggregation-and-grouping)
8. [Subqueries and Views](#subqueries-and-views)
9. [Indexing and Performance Optimization](#indexing-and-performance-optimization)
10. [Transactions and Concurrency Control](#transactions-and-concurrency-control)
11. [Advanced Topics](#advanced-topics)
12. [Best Practices](#best-practices)
13. [Recommended Learning Resources](#recommended-learning-resources)
14. [Exercises and Solutions](#exercises-and-solutions)


## Create Database Schema
```
create database online_testing;
```
## Use Database Schema
```
use online_testing;
```
## Create Table USER_TYPE
This table is created to distinguish between different types of users
```
CREATE TABLE user_type (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);
```
-- Table: user_info
```
CREATE TABLE user_info (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) ,
    email VARCHAR(255) NOT NULL UNIQUE,
    is_active BOOL DEFAULT TRUE,
    registered_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    user_type_id INT,
    FOREIGN KEY (user_type_id) REFERENCES user_type(id)
);
```
-- Table: login_info
```
CREATE TABLE login_info (
    user_id INT PRIMARY KEY,
    username VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    temp_password VARCHAR(255),
    is_locked BOOL DEFAULT FALSE,
    attempts INT DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES user_info(user_id)
);
```
-- Table: password_info
```
CREATE TABLE password_info (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES user_info(user_id)
);
```
-- Table: session_info
```
CREATE TABLE session_info (
    session_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    start_time DATETIME NOT NULL,
    end_time DATETIME,
    extended_count INT DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES user_info(user_id)
);
```
-- Table: exam_status
```
CREATE TABLE exam_status (
    status_id INT AUTO_INCREMENT PRIMARY KEY,
    status_name VARCHAR(100) NOT NULL UNIQUE
);
```
-- Table: type_info
```
CREATE TABLE type_info (
    type_id INT AUTO_INCREMENT PRIMARY KEY,
    type_name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT
);
```
-- Table: path_info
```
CREATE TABLE path_info (
    path_id INT AUTO_INCREMENT PRIMARY KEY,
    path VARCHAR(255) NOT NULL
);
```
-- Table: university_info
```
CREATE TABLE university_info (
    university_id INT AUTO_INCREMENT PRIMARY KEY,
    university_name VARCHAR(255) NOT NULL UNIQUE
);
```
-- Table: user_university_map
```
CREATE TABLE user_university_map (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    univ_id INT,
    FOREIGN KEY (user_id) REFERENCES user_info(user_id),
    FOREIGN KEY (univ_id) REFERENCES university_info(university_id)
);
```
-- Table: exam_info
```
CREATE TABLE exam_info (
    exam_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    start_time DATETIME NOT NULL,
    end_time DATETIME NOT NULL,
    duration INT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    update_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    total_points INT NOT NULL,
    auto_grade BOOL DEFAULT TRUE,
    created_user_id INT,
    updated_user_id INT,
    status_id INT,
    FOREIGN KEY (created_user_id) REFERENCES user_info(user_id),
    FOREIGN KEY (updated_user_id) REFERENCES user_info(user_id),
    FOREIGN KEY (status_id) REFERENCES exam_status(status_id)
);
```
-- Table: question_info
```
CREATE TABLE question_info (
    question_id INT AUTO_INCREMENT PRIMARY KEY,
    question_title TEXT NOT NULL,
    question_details_text TEXT,
    points INT NOT NULL,
    ques_img_path_id VARCHAR(255),
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    created_user_id INT,
    updated_user_id INT,
    question_type_id INT,
    FOREIGN KEY (created_user_id) REFERENCES user_info(user_id),
    FOREIGN KEY (updated_user_id) REFERENCES user_info(user_id),
    FOREIGN KEY (question_type_id) REFERENCES type_info(type_id)
);
```
-- Table: option_info
```
CREATE TABLE option_info (
    option_id INT AUTO_INCREMENT PRIMARY KEY,
    option_text TEXT NOT NULL,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    option_img_path_id VARCHAR(255),
    created_user_id INT,
    updated_user_id INT,
    option_type_id INT,
    FOREIGN KEY (created_user_id) REFERENCES user_info(user_id),
    FOREIGN KEY (updated_user_id) REFERENCES user_info(user_id),
    FOREIGN KEY (option_type_id) REFERENCES type_info(type_id)
);
```
-- Table: exam_question_map
```
CREATE TABLE exam_question_map (
    exam_id INT,
    question_id INT,
    PRIMARY KEY (exam_id, question_id),
    FOREIGN KEY (exam_id) REFERENCES exam_info(exam_id),
    FOREIGN KEY (question_id) REFERENCES question_info(question_id)
);
```
-- Table: question_option_map
```
CREATE TABLE question_option_map (
    question_id INT,
    option_id INT,
    is_correct BOOL DEFAULT FALSE,
    PRIMARY KEY (question_id, option_id),
    FOREIGN KEY (question_id) REFERENCES question_info(question_id),
    FOREIGN KEY (option_id) REFERENCES option_info(option_id)
);
```

-- Table: stud_resp_info
```
CREATE TABLE stud_resp_info (
    response_id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT,
    exam_id INT,
    question_id INT,
    option_id INT,
    answer_text VARCHAR(255),
    answer_image_path INT,
    answer_file_path INT,
    FOREIGN KEY (student_id) REFERENCES user_info(user_id),
    FOREIGN KEY (exam_id) REFERENCES exam_info(exam_id),
    FOREIGN KEY (question_id) REFERENCES question_info(question_id),
    FOREIGN KEY (option_id) REFERENCES option_info(option_id)
);
```
-- Table: stud_resp_feedback_info
```
CREATE TABLE stud_resp_feedback_info (
    feedback_id INT,
    feedback_provider_id INT,
    response_id INT,
    feedback TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    is_correct BOOL,
    points INT,
    PRIMARY KEY (feedback_id),
    FOREIGN KEY (feedback_provider_id) REFERENCES user_info(user_id),
    FOREIGN KEY (response_id) REFERENCES stud_resp_info(response_id)
);
```
-- Table: stud_result_info
```
CREATE TABLE stud_result_info (
    result_id INT AUTO_INCREMENT PRIMARY KEY,
    exam_id INT,
    student_id INT,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    total_points INT,
    FOREIGN KEY (exam_id) REFERENCES exam_info(exam_id),
    FOREIGN KEY (student_id) REFERENCES user_info(user_id)
);
```