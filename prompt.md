# Student Performance Analytics System - Development Prompt

## Project Overview

Build a student performance analytics and reporting system web application that analyzes student performance data to generate reports and insights. The system should help educators track academic progress, identify areas for improvement, and provide actionable recommendations to enhance student learning outcomes.

---

## Technology Stack Recommendations

### Frontend
- **Framework**: React.js (with Vite for fast development)
- **Routing**: React Router v6
- **State Management**: React Context API or Zustand
- **HTTP Client**: Axios or Fetch API
- **Charts/Visualization**: Chart.js, Recharts, or Recharts
- **Styling**: Plain CSS with CSS Variables (no Tailwind/Bootstrap - to keep it human-written looking)
- **Icons**: Lucide React or React Icons

### Backend (Optional - for full-stack)
- **Runtime**: Node.js with Express
- **Database**: MongoDB or PostgreSQL
- **Authentication**: JWT tokens

---

## Project Structure (File Organization)

```
student-analytics/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── common/
│   │   │   ├── Button.jsx
│   │   │   ├── Button.css
│   │   │   ├── Input.jsx
│   │   │   ├── Input.css
│   │   │   ├── Card.jsx
│   │   │   ├── Card.css
│   │   │   ├── Modal.jsx
│   │   │   └── Modal.css
│   │   ├── navbar/
│   │   │   ├── Navbar.jsx
│   │   │   └── Navbar.css
│   │   ├── sidebar/
│   │   │   ├── Sidebar.jsx
│   │   │   └── Sidebar.css
│   │   └── charts/
│   │       ├── PerformanceChart.jsx
│   │       ├── PerformanceChart.css
│   │       ├── ProgressBar.jsx
│   │       └── ProgressBar.css
│   ├── pages/
│   │   ├── LandingPage/
│   │   │   ├── LandingPage.jsx
│   │   │   └── LandingPage.css
│   │   ├── Login/
│   │   │   ├── Login.jsx
│   │   │   └── Login.css
│   │   ├── Register/
│   │   │   ├── Register.jsx
│   │   │   └── Register.css
│   │   ├── AdminDashboard/
│   │   │   ├── AdminDashboard.jsx
│   │   │   └── AdminDashboard.css
│   │   ├── StudentDashboard/
│   │   │   ├── StudentDashboard.jsx
│   │   │   └── StudentDashboard.css
│   │   ├── AddStudent/
│   │   │   ├── AddStudent.jsx
│   │   │   └── AddStudent.css
│   │   ├── StudentList/
│   │   │   ├── StudentList.jsx
│   │   │   └── StudentList.css
│   │   ├── AddGrades/
│   │   │   ├── AddGrades.jsx
│   │   │   └── AddGrades.css
│   │   ├── PerformanceReport/
│   │   │   ├── PerformanceReport.jsx
│   │   │   └── PerformanceReport.css
│   │   ├── StudentProfile/
│   │   │   ├── StudentProfile.jsx
│   │   │   └── StudentProfile.css
│   │   └── NotFound/
│   │       ├── NotFound.jsx
│   │       └── NotFound.css
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── AuthContext.css
│   ├── services/
│   │   ├── api.js
│   │   └── authService.js
│   ├── utils/
│   │   ├── helpers.js
│   │   └── constants.js
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── package.json
└── vite.config.js
```

---

## User Roles & Features

### Admin (Teacher) Features
1. **Login/Register** - Secure authentication system
2. **Dashboard** - Overview of all students, class performance
3. **Add Student** - Form to register new students with details (name, email, class, roll number)
4. **Student List** - View all students in a table with search/filter
5. **Add Grades** - Input grades for students in different subjects
6. **Performance Reports** - Generate detailed reports with charts
7. **Analytics** - Class-wise performance, subject-wise analysis
8. **Recommendations** - AI-suggested improvements for students

### Student Features
1. **Login** - Student login with credentials
2. **Dashboard** - Personal performance overview
3. **View Grades** - Check grades in all subjects
4. **Performance Report** - Detailed personal performance analysis
5. **Progress Tracking** - Track academic progress over time
6. **Areas for Improvement** - Identify weak subjects/topics
7. **Recommendations** - Personalized learning suggestions

---

## Page Descriptions

### 1. Landing Page (`/`)
- Hero section with system introduction
- Features overview (3-4 key features)
- Call-to-action buttons (Login, Register)
- Simple navigation
- Clean, minimal design

### 2. Login Page (`/login`)
- Email/username input field
- Password input field
- "Remember me" checkbox
- Login button
- Link to register page
- Role selector (Admin/Student)

### 3. Register Page (`/register`)
- Full name input
- Email input
- Password input
- Confirm password input
- Role selection (Admin/Student)
- Register button

### 4. Admin Dashboard (`/admin/dashboard`)
- Summary cards (total students, average score, etc.)
- Quick stats overview
- Recent activity feed
- Quick action buttons
- Class performance chart

### 5. Student Dashboard (`/student/dashboard`)
- Welcome message with student name
- Current GPA/percentage
- Recent grades
- Performance trend chart
- Quick links to sections

### 6. Add Student Page (`/admin/add-student`)
- Form fields: Name, Email, Phone, Class, Roll Number, Date of Birth
- Submit button
- Form validation

### 7. Student List Page (`/admin/students`)
- Searchable/filterable table
- Columns: Roll No, Name, Email, Class, Actions
- Edit/Delete actions
- Pagination

### 8. Add Grades Page (`/admin/add-grades`)
- Student selection dropdown
- Subject selection
- Marks input
- Grade calculation
- Submit button

### 9. Performance Report Page (`/student/report` or `/admin/student/:id/report`)
- Student information header
- Subject-wise performance chart (bar chart)
- Overall performance pie chart
- Grade trends (line chart)
- Attendance summary
- Teacher comments
- Download/Print option

### 10. Student Profile Page (`/student/profile` or `/admin/student/:id`)
- Personal information
- Academic history
- Performance graphs
- Achievements
- Edit profile option (for students)

---

## CSS Design Guidelines (Human-Written Style)

### Color Palette
- **Primary**: `#2563eb` (Blue - for buttons, links)
- **Secondary**: `#64748b` (Slate - for text)
- **Accent**: `#10b981` (Green - for success)
- **Error**: `#ef4444` (Red - for errors)
- **Background**: `#f8fafc` (Light gray)
- **Card Background**: `#ffffff` (White)
- **Text Primary**: `#1e293b` (Dark slate)
- **Text Secondary**: `#64748b` (Medium slate)
- **Border**: `#e2e8f0` (Light border)

### Typography
- **Font Family**: `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`
- **Heading 1**: 32px, font-weight 700
- **Heading 2**: 24px, font-weight 600
- **Heading 3**: 20px, font-weight 600
- **Body**: 16px, font-weight 400
- **Small**: 14px, font-weight 400

### Spacing System
- **xs**: 4px
- **sm**: 8px
- **md**: 16px
- **lg**: 24px
- **xl**: 32px
- **2xl**: 48px

### Button Styles
```css
.btn {
  padding: 10px 20px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  border: none;
  transition: all 0.2s ease;
}

.btn-primary {
  background-color: #2563eb;
  color: white;
}

.btn-primary:hover {
  background-color: #1d4ed8;
}
```

### Card Styles
```
css
.card {
  background: white;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  border: 1px solid #e2e8f0;
}
```

### Input Styles
```
css
.input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 14px;
  transition: border-color 0.2s;
}

.input:focus {
  outline: none;
  border-color: #2563eb;
}
```

---

## Example Components Structure

### Button Component Example
```
jsx
// src/components/common/Button.jsx
import './Button.css';

function Button({ 
  children, 
  variant = 'primary', 
  onClick, 
  type = 'button',
  disabled = false,
  className = ''
}) {
  return (
    <button
      type={type}
      className={`btn btn-${variant} ${className}`}
      onClick={onClick}
      disabled={disabled}
    >
      {children}
    </button>
  );
}

export default Button;
```

### Page Component Example
```
jsx
// src/pages/Login/Login.jsx
import { useState } from 'react';
import { Link, useNavigate } from 'react-router-dom';
import Button from '../../components/common/Button';
import Input from '../../components/common/Input';
import './Login.css';

function Login() {
  const navigate = useNavigate();
  const [formData, setFormData] = useState({
    email: '',
    password: '',
    role: 'student'
  });

  const handleChange = (e) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // Add login logic here
  };

  return (
    <div className="login-page">
      <div className="login-container">
        <h1>Welcome Back</h1>
        <p className="login-subtitle">Sign in to continue</p>
        
        <form onSubmit={handleSubmit} className="login-form">
          <Input
            label="Email"
            type="email"
            name="email"
            value={formData.email}
            onChange={handleChange}
            placeholder="Enter your email"
          />
          
          <Input
            label="Password"
            type="password"
            name="password"
            value={formData.password}
            onChange={handleChange}
            placeholder="Enter your password"
          />
          
          <div className="form-group">
            <label>
              <input 
                type="radio" 
                name="role" 
                value="student"
                checked={formData.role === 'student'}
                onChange={handleChange}
              />
              Student
            </label>
            <label>
              <input 
                type="radio" 
                name="role" 
                value="admin"
                checked={formData.role === 'admin'}
                onChange={handleChange}
              />
              Teacher/Admin
            </label>
          </div>
          
          <Button type="submit" variant="primary">
            Sign In
          </Button>
        </form>
        
        <p className="login-footer">
          Don't have an account? <Link to="/register">Register here</Link>
        </p>
      </div>
    </div>
  );
}

export default Login;
```

---

## Key Implementation Notes

1. **No AI-generated code style**: Write code as a human developer would - with meaningful variable names, proper comments, logical structure

2. **Separate CSS files**: Every component and page should have its own CSS file

3. **Responsive design**: Make it work on mobile and tablet devices

4. **Form validation**: Add proper form validation with error messages

5. **Loading states**: Show loading indicators during API calls

6. **Error handling**: Display user-friendly error messages

7. **Protected routes**: Implement route guards for authenticated pages

8. **Mock data**: Use mock data for demonstration if no backend

---

## Development Approach

1. **Phase 1**: Set up React project with Vite
2. **Phase 2**: Create common components (Button, Input, Card)
3. **Phase 3**: Build Landing Page and Authentication pages
4. **Phase 4**: Create Admin Dashboard and features
5. **Phase 5**: Create Student Dashboard and features
6. **Phase 6**: Add charts and visualizations
7. **Phase 7**: Testing and refinement

---

## Sample Data Structure

### Student Object
```
javascript
{
  id: 1,
  name: "John Doe",
  email: "john@example.com",
  phone: "1234567890",
  class: "Class 10-A",
  rollNumber: "101",
  dateOfBirth: "2005-05-15",
  address: "123 Main Street",
  createdAt: "2024-01-01"
}
```

### Grade Object
```
javascript
{
  id: 1,
  studentId: 1,
  subject: "Mathematics",
  marks: 85,
  grade: "A",
  semester: "Fall 2024",
  date: "2024-12-01"
}
```

### Performance Report
```
javascript
{
  studentId: 1,
  overallPercentage: 82.5,
  grades: [
    { subject: "Mathematics", marks: 85, grade: "A" },
    { subject: "Science", marks: 78, grade: "B+" },
    { subject: "English", marks: 82, grade: "A-" },
    { subject: "History", marks: 80, grade: "A-" },
    { subject: "Geography", marks: 88, grade: "A" }
  ],
  attendance: 95,
  trend: "improving",
  recommendations: [
    "Focus more on Science practicals",
    "Maintain current study routine"
  ]
}
```

---

This prompt provides a complete roadmap for building the student performance analytics system with proper file structure, component organization, and human-written code style.
