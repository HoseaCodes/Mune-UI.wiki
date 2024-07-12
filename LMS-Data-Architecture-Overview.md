
### Components and Features

1. **Authentication (Auth)**:
   - **AWS Cognito**: Handles user registration, login, logout, password management, and user pools.

2. **Course Management**:
   - **Create a Course**: Full CRUD functionality using AWS Lambda and DynamoDB.
   - **Create Course Chapters**: Full CRUD functionality for managing chapters within courses.

3. **Student Interaction**:
   - **Course Viewing**: Allow students to view free courses and access premium courses behind a paywall.
   - **Student History**: Track the history of courses taken and paid for by students.

4. **Admin Features**:
   - **Full CRUD**: Admins can manage courses, chapters, and assign students to courses.

### Detailed Data Architecture

#### 1. User Authentication and Management
- **AWS Cognito**:
  - **User Pools**: Store and manage user profiles and authentication.
  - **Identity Pools**: Provide temporary AWS credentials to access other AWS services.

#### 2. DynamoDB Tables
1. **Users Table**:
   - **Attributes**: `UserId (PK)`, `Username`, `Email`, `PasswordHash`, `Role`, `CreatedAt`, `UpdatedAt`, `ProfileData (JSON)`
   ```json
   {
     "UserID": "STRING (Partition Key)",
     "Username": "STRING",
     "Email": "STRING",
     "PasswordHash": "STRING",
     "Role": "STRING (Admin/Student)",
     "CreatedAt": "TIMESTAMP",
     "UpdatedAt": "TIMESTAMP",
     "Profile": "JSON"
   }
   ```
2. **Courses Table**:
   - **Attributes**: `CourseId (PK)`, `Title`, `Description`, `Price`, `CreatedBy`, `CreatedAt`, `UpdatedAt`, `IsPremium`, `Chapters (JSON)`
   ```json
   {
     "CourseID": "STRING (Partition Key)",
     "Title": "STRING",
     "Description": "STRING",
     "Price": "STRING",
     "CreatedAt": "TIMESTAMP",
     "UpdatedAt": "TIMESTAMP",
     "IsPremium": "BOOLEAN",
     "Chapters": "JSON"
   }
   ```

3. **Chapters Table**:
   - **Attributes**: `ChapterId (PK)`, `CourseId (SK)`, `Title`, `Content`, `CreatedAt`, `UpdatedAt`
   ```json
   {
     "ChapterID": "STRING (Partition Key)",
     "CourseID": "STRING (Sort Key)",
     "Title": "STRING",
     "Content": "STRING",
     "CreatedAt": "TIMESTAMP",
     "UpdatedAt": "TIMESTAMP"
   }
   ```

4. **StudentCourses Table**:
   - **Attributes**: `StudentId (PK)`, `UserID (SK)`, `CourseId (SK)`, `ChapterID (SK)`, `Status (Free/Paid)`, `Action`, `StartDate`, `EndDate`
   ```json
   {
     "StudentId": "STRING (Partition Key)",
     "UserID": "STRING",
     "CourseID": "STRING",
     "ChapterID": "STRING",
     "Status": "STRING",
     "Action": "STRING (Viewed/Completed)",
     "StartDate": "TIMESTAMP",
     "EndDate": "TIMESTAMP",
   }
   ```

5. **CourseHistory Table**:
   - **Attributes**: `HistoryId (PK)`, `StudentId (SK)`, `CourseId (SK)`, `Title`, `Content`, `CreatedAt`, `UpdatedAt`, `CompletedAt`, `ProgressData (JSON)`
   ```json
   {
     "HistoryId": "STRING (Partition Key)",
     "StudentId": "STRING (Sort Key)",
     "CourseID": "STRING (Sort Key)",
     "Title": "STRING",
     "Content": "STRING",
     "CreatedAt": "TIMESTAMP",
     "UpdatedAt": "TIMESTAMP",
     "CompletedAt": "TIMESTAMP",
     "ProgressData": "JSON"
   }
   ```

#### 3. AWS Lambda Functions
1. **Auth Functions**:
   - `registerUser`
   - `loginUser`
   - `logoutUser`
   - `getUserProfile`
   - `updateUserProfile`

2. **Course Functions**:
   - `createCourse`
   - `getCourse`
   - `updateCourse`
   - `deleteCourse`

3. **Chapter Functions**:
   - `createChapter`
   - `getChapter`
   - `updateChapter`
   - `deleteChapter`

4. **Student Interaction Functions**:
   - `viewCourse`
   - `payForCourse`
   - `getStudentCourses`
   - `getCourseHistory`

5. **Admin Functions**:
   - `assignStudentToCourse`
   - `getAllCourses`
   - `getAllStudents`

#### 4. API Gateway
- **Endpoints**:
  - `/auth/*`: Routes for authentication (login, logout, registration)
  - `/courses/*`: Routes for course CRUD operations
  - `/chapters/*`: Routes for chapter CRUD operations
  - `/students/*`: Routes for student interaction and history
  - `/admin/*`: Routes for admin-specific operations

#### 5. AWS S3
- **Buckets**:
  - `course-materials`: Store course-related media and files.

### Data Flow

1. **User Registration/Login**:
   - User registers or logs in via the React frontend.
   - Requests are handled by AWS Cognito.
   - Upon successful login, Cognito issues JWT tokens for session management.

2. **Course and Chapter Management**:
   - Admins create, read, update, or delete courses and chapters via the React frontend.
   - Requests are routed through API Gateway to the respective Lambda functions.
   - Lambda functions interact with DynamoDB to perform the necessary CRUD operations.

3. **Student Interaction**:
   - Students view or pay for courses via the React frontend.
   - Requests are routed through API Gateway to the respective Lambda functions.
   - Lambda functions interact with DynamoDB to update student course status and history.

4. **Admin Operations**:
   - Admins manage student assignments and course data via the React frontend.
   - Requests are routed through API Gateway to the respective Lambda functions.
   - Lambda functions interact with DynamoDB to perform the necessary CRUD operations.

5. **File Storage**:
   - Course materials and media files are uploaded to AWS S3.
   - S3 URLs are stored in the respective DynamoDB tables for easy access.


### Notes

- Ensure proper IAM roles and policies for secure access to AWS services.
- Implement validation and error handling in Lambda functions.
- Use CloudWatch for logging and monitoring.
- Consider using AWS AppSync for real-time data synchronization if needed.
