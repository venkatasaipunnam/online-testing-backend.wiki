Here’s the code in GitHub wiki format as requested:

# MySQL Database Setup

Execute the below SQL code one by one to set up the database locally.

## Table of Contents
1. [Create Database Schema](#create-database-schema)
1. [Use Database Schema](#use-database-schema)
1. [Create User Type Table](#create-table-user_type)
1. [Create User Info Table](#create-table-user_info)
1. [Create Login Info Table](#create-table-login_info)
1. [Create Last Login Info](#create-table-last_login_info)
1. [Create Password Info Table](#create-table-password_info)
1. [Create Session Info Table](#create-table-session_info)
1. [Create Exam Status Table](#create-table-exam_status)
1. [Create Type Info Table](#create-table-type_info)
1. [Create Path Info Table](#create-table-path_info)
1. [Create University Info Table](#create-table-university_info)
1. [Create User University Map Table](#create-table-user_university_map)
1. [Create Exam Info Table](#create-table-exam_info)
1. [Create Question Info Table](#create-table-question_info)
1. [Create Option Info Table](#create-table-option_info)
1. [Create Exam Question Map Table](#create-table-exam_question_map)
1. [Create Question Option Map Table](#create-table-question_option_map)
1. [Create Student Exam Info Table](#create-table-stud_exam_info)
1. [Create Student Response Info Table](#create-table-stud_resp_info)
1. [Create Student Response Feedback Info Table](#create-table-stud_resp_feedback_info)
1. [Create Student Result Info Table](#create-table-stud_result_info)
1. [Create Exam Assigned Map Table](#create-table-exam_assigned_map)

## Create Database Schema
```sql
CREATE DATABASE online_testing;
```

## Use Database Schema
```sql
use online_testing;
```

## Create Table USER_TYPE
This table is created to distinguish between different types of users
```sql
CREATE TABLE user_type (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE
);
```

## Create Table USER_INFO
```sql
CREATE TABLE user_info (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100),
    email VARCHAR(255) NOT NULL UNIQUE,
    is_active BOOL DEFAULT TRUE,
    registered_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    user_type_id INT,
    FOREIGN KEY (user_type_id) REFERENCES user_type(id)
);
```

## Create Table LOGIN_INFO
```sql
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

## Create Table LAST_LOGIN_INFO
```sql
CREATE TABLE last_login_info (
    id INT AUTO_INCREMENT PRIMARY KEY,
    last_login DATETIME DEFAULT CURRENT_TIMESTAMP,
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES user_info(user_id)
);
```

## Create Table PASSWORD_INFO
```sql
CREATE TABLE password_info (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES user_info(user_id)
);
```

## Create Table SESSION_INFO
```sql
CREATE TABLE session_info (
    session_id CHAR(36) PRIMARY KEY,
    user_id INT NOT NULL,
    start_time DATETIME NOT NULL,
    end_time DATETIME,
    extended_count INT DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES user_info(user_id)
);
```

## Create Table EXAM_STATUS
```sql
CREATE TABLE exam_status (
    status_id INT AUTO_INCREMENT PRIMARY KEY,
    status_name VARCHAR(100) NOT NULL UNIQUE
);
```

## Create Table TYPE_INFO
```sql
CREATE TABLE type_info (
    type_id INT AUTO_INCREMENT PRIMARY KEY,
    type_name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT
);
```

## Create Table PATH_INFO
```sql
CREATE TABLE path_info (
    path_id INT AUTO_INCREMENT PRIMARY KEY,
    path VARCHAR(255) NOT NULL
);
```

## Create Table UNIVERSITY_INFO
```sql
CREATE TABLE university_info (
    university_id INT AUTO_INCREMENT PRIMARY KEY,
    university_name VARCHAR(255) NOT NULL UNIQUE
);
```

## Create Table USER_UNIVERSITY_MAP
```sql
CREATE TABLE user_university_map (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    univ_id INT,
    FOREIGN KEY (user_id) REFERENCES user_info(user_id),
    FOREIGN KEY (univ_id) REFERENCES university_info(university_id)
);
```

## Create Table EXAM_INFO
```sql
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

## Create Table QUESTION_INFO
```sql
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

## Create Table OPTION_INFO
```sql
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

## Create Table EXAM_QUESTION_MAP
```sql
CREATE TABLE exam_question_map (
    exam_id INT,
    question_id INT,
    PRIMARY KEY (exam_id, question_id),
    FOREIGN KEY (exam_id) REFERENCES exam_info(exam_id),
    FOREIGN KEY (question_id) REFERENCES question_info(question_id)
);
```

## Create Table QUESTION_OPTION_MAP
```sql
CREATE TABLE question_option_map (
    question_id INT,
    option_id INT,
    is_correct BOOL DEFAULT FALSE,
    PRIMARY KEY (question_id, option_id),
    FOREIGN KEY (question_id) REFERENCES question_info(question_id),
    FOREIGN KEY (option_id) REFERENCES option_info(option_id)
);
```
## Create Table STUD_EXAM_INFO
```sql
CREATE TABLE stud_result_info (
    stud_exam_id INT AUTO_INCREMENT PRIMARY KEY,
    exam_id INT,
    student_id INT,
    start_time DATETIME,
    end_time DATETIME,
    FOREIGN KEY (exam_id) REFERENCES exam_info(exam_id),
    FOREIGN KEY (student_id) REFERENCES user_info(user_id)
);
```
## Create Table STUD_RESP_INFO
```sql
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

## Create Table STUD_RESP_FEEDBACK_INFO
```sql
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

## Create Table STUD_RESULT_INFO
```sql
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

## Create Table exam_assigned_map
```sql
CREATE TABLE online_testing.exam_assigned_map (
    exam_id INT,
    email VARCHAR(100),
    PRIMARY KEY (exam_id, email),
    FOREIGN KEY (exam_id) REFERENCES exam_info(exam_id)
);
```