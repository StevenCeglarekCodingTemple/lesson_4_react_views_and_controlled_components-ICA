# In-Class Assignment: User Registration Form

## Objective
Build a complete user registration form with real-time validation, error handling, and form submission.

## Requirements
- **Fields**: First name, last name, email, password, confirm password
- **Validation**: Real-time validation with error messages
- **Features**: Loading state, form reset, success message
- **Technical**: Controlled components, object state, preventDefault()

## Quick Start
```jsx
import React, { useState } from 'react';

function UserRegistrationForm() {
  const [formData, setFormData] = useState({
    firstName: '',
    lastName: '',
    email: '',
    password: '',
    confirmPassword: ''
  });
  
  const [errors, setErrors] = useState({});
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [isSubmitted, setIsSubmitted] = useState(false);

  // TODO: Add your validation and handlers here
  
  return (
    <form>
      {/* TODO: Add your form fields here */}
    </form>
  );
}
```

## Step-by-Step Guide

### 1. Set Up State
```jsx
const [formData, setFormData] = useState({
  firstName: '',
  lastName: '',
  email: '',
  password: '',
  confirmPassword: ''
});
const [errors, setErrors] = useState({});
const [isSubmitting, setIsSubmitting] = useState(false);
const [isSubmitted, setIsSubmitted] = useState(false);
```

### 2. Create Validation
```jsx
const validateField = (name, value) => {
  switch (name) {
    case 'firstName':
    case 'lastName':
      return value.trim().length >= 2 ? '' : 'Must be at least 2 characters';
    case 'email':
      return /\S+@\S+\.\S+/.test(value) ? '' : 'Please enter a valid email';
    case 'password':
      return value.length >= 8 ? '' : 'Password must be at least 8 characters';
    case 'confirmPassword':
      return value === formData.password ? '' : 'Passwords do not match';
    default:
      return '';
  }
};
```

### 3. Handle Changes
```jsx
const handleChange = (event) => {
  const { name, value } = event.target;
  setFormData(prevData => ({ ...prevData, [name]: value }));
  
  // Real-time validation
  const error = validateField(name, value);
  setErrors(prevErrors => ({ ...prevErrors, [name]: error }));
};
```

### 4. Handle Submission
```jsx
const handleSubmit = async (event) => {
  event.preventDefault();
  
  // Validate form
  const newErrors = {};
  Object.keys(formData).forEach(key => {
    const error = validateField(key, formData[key]);
    if (error) newErrors[key] = error;
  });
  
  if (Object.keys(newErrors).length > 0) {
    setErrors(newErrors);
    return;
  }
  
  setIsSubmitting(true);
  try {
    await new Promise(resolve => setTimeout(resolve, 2000));
    setIsSubmitted(true);
    setFormData({ firstName: '', lastName: '', email: '', password: '', confirmPassword: '' });
  } finally {
    setIsSubmitting(false);
  }
};
```

### 5. Build Form JSX
```jsx
return (
  <form onSubmit={handleSubmit}>
    <div>
      <label htmlFor="firstName">First Name:</label>
      <input
        type="text"
        id="firstName"
        name="firstName"
        value={formData.firstName}
        onChange={handleChange}
        className={errors.firstName ? 'error' : ''}
        required
      />
      {errors.firstName && <span className="error">{errors.firstName}</span>}
    </div>
    
    {/* Repeat for other fields... */}
    
    <button type="submit" disabled={isSubmitting}>
      {isSubmitting ? 'Creating Account...' : 'Create Account'}
    </button>
  </form>
);
```

## Success State
```jsx
if (isSubmitted) {
  return (
    <div>
      <h2>Registration Successful!</h2>
      <p>Welcome, {formData.firstName}!</p>
      <button onClick={() => setIsSubmitted(false)}>
        Register Another User
      </button>
    </div>
  );
}
```

## Checkpoints
- [ ] Form renders without errors
- [ ] All input fields are present and controlled
- [ ] Real-time validation works
- [ ] Error messages display correctly
- [ ] Form submission prevents page refresh
- [ ] Loading state shows during submission
- [ ] Success message displays after submission
- [ ] Form resets after successful submission

## Bonus Challenges
- Add password strength indicator
- Implement form persistence with localStorage
- Add form field animations
- Improve accessibility with ARIA labels
