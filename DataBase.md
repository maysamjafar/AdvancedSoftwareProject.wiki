# Craft Project Management Database Schema

## Introduction
This wiki document provides an overview of the database schema for a craft project management system. The schema includes tables for user profiles, craft projects, project collaborations, resource sharing, and finished projects.

## Tables
### 1. User Profile Table (`user_profile`)
- **Columns**:
  - `user_id`: INT (Primary Key, Auto Increment)
  - `username`: VARCHAR(50) (Not Null)
  - `email`: VARCHAR(255) (Not Null)
  - `password`: VARCHAR(255) (Not Null)
  - `craft_skills`: TEXT
  - `craft_interests`: TEXT
  - `created_at`: TIMESTAMP (Default: Current Timestamp)
  - `updated_at`: TIMESTAMP (Default: Current Timestamp, On Update: Current Timestamp)
- **Description**: Stores information about registered users, including their skills, interests, and registration timestamps.

### 2. Craft Project Table (`craft_project`)
- **Columns**:
  - `project_id`: INT (Primary Key, Auto Increment)
  - `title`: VARCHAR(255) (Not Null)
  - `description`: TEXT
  - `difficulty_level`: ENUM('Beginner', 'Intermediate', 'Advanced') (Not Null)
  - `materials`: TEXT
  - `group_size`: INT
  - `created_at`: TIMESTAMP (Default: Current Timestamp)
  - `updated_at`: TIMESTAMP (Default: Current Timestamp, On Update: Current Timestamp)
- **Description**: Stores information about craft projects, including title, description, difficulty level, required materials, and group size.

### 3. Project Collaboration Table (`project_collaboration`)
- **Columns**:
  - `collaboration_id`: INT (Primary Key, Auto Increment)
  - `project_id`: INT (Foreign Key: `craft_project.project_id`)
  - `user_id`: INT (Foreign Key: `user_profile.user_id`)
  - `task_assignment`: TEXT
  - `communication_tools`: VARCHAR(255)
- **Description**: Stores information about collaborations between users on specific craft projects, including task assignments and communication tools.

### 4. Resource Sharing Table (`resource_sharing`)
- **Columns**:
  - `resource_id`: INT (Primary Key, Auto Increment)
  - `user_id`: INT (Foreign Key: `user_profile.user_id`)
  - `material_name`: VARCHAR(255)
  - `quantity`: INT
  - `availability_status`: ENUM('Available', 'Unavailable')
- **Description**: Stores information about shared resources among users, including material names, quantities, and availability status.

### 5. Finished Projects Table (`finished_projects`)
- **Columns**:
  - `finished_project_id`: INT (Primary Key, Auto Increment)
  - `project_id`: INT (Foreign Key: `craft_project.project_id`)
  - `user_id`: INT (Foreign Key: `user_profile.user_id`)
  - `image_url`: VARCHAR(255)
  - `description`: TEXT
  - `share_date`: TIMESTAMP
- **Description**: Stores information about finished craft projects, including project descriptions, images, and sharing timestamps.

## Sample Data
For sample data inserted into these tables, please refer to the provided SQL statements in the request.
