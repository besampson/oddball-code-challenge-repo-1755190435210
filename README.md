# oddball-code-challenge-repo-1755190435210

# Coding Challenge

## Problem Description
You are tasked with building a simple form management application that allows users to create and manage forms dynamically. The application should allow users to define forms based on JSON schema definitions, validate user input, and submit form data to a backend API. 

Your application will be composed of a React front-end and a Ruby on Rails back-end. The front-end will be responsible for rendering forms based on schemas provided by the user, while the back-end will handle API requests for form submissions.

## Requirements
1. **Frontend (React)**
   - Create reusable form components that can render different types of input fields (text, number, dropdown, checkbox).
   - Implement form validation based on the JSON schema, ensuring fields are validated before submission.
   - Create a submission button that sends the form data to the backend API.
   - Ensure the application is responsive and follows accessibility best practices (WCAG, Section 508).

2. **Backend (Ruby on Rails)**
   - Create a Rails API that accepts form submissions.
   - Implement controller actions to handle form data validation and storage.
   - Ensure the API is secure and adheres to RESTful principles.

3. **JSON Schema Support**
   - Use the JSON schema to define the structure of the forms and validate user inputs accordingly.

4. **Testing**
   - Write unit tests for both frontend and backend components.
   - Include tests to validate the form input and API responses.

## Technical Specifications
- **Frontend**
  - React (latest version)
  - Use of a JSON Schema Form library (e.g., `react-jsonschema-form`)
  - Styles can be done using CSS or any preferred CSS-in-JS library

- **Backend**
  - Ruby on Rails (latest version)
  - PostgreSQL or SQLite as a database (whichever is more convenient for testing)
  - RSpec for testing

## Evaluation Criteria
- Code Quality: Clean, readable, and well-structured code adhering to best practices.
- Functionality: Complete and working implementation of the specified features.
- Testing: Comprehensive test coverage for both frontend and backend components.
- Accessibility: Ensure that forms are accessible and meet WCAG standards.
- Performance: The application should be performant, especially on form validation and data submission.

## Submission Instructions
1. Fork this repository and create a new branch for your solution.
2. Implement the application as specified in the requirements.
3. Write tests to cover your implementation.
4. Once completed, create a pull request to submit your solution.
5. Include a README file explaining your design choices, how to run the application, and any known issues or bugs.

---

### Starter Code Files
Below are the starter files with some intentional bugs included. Please address these bugs as you work on the challenge.

#### `frontend/src/App.js`
```javascript
import React from 'react';
import FormBuilder from './FormBuilder';

const App = () => {
  return (
    <div className="App">
      <h1>Dynamic Form Builder</h1>
      <FormBuilder />
    </div>
  );
};

export default App;
```

#### `frontend/src/FormBuilder.js`
```javascript
import React, { useState } from 'react';
import { JSONSchemaForm } from 'react-jsonschema-form';

const schema = {
  type: "object",
  properties: {
    name: { type: "string", title: "Name", default: "" },
    age: { type: "integer", title: "Age", default: 30 }
  }
};

const FormBuilder = () => {
  const [formData, setFormData] = useState({});

  const onSubmit = ({ formData }) => {
    fetch('/api/forms', {
      method: 'POST',
      body: JSON.stringify(formData),
      headers: {
        'Content-Type': 'application/json'
      }
    })
    .then(response => response.json())
    .then(data => console.log("Form submitted successfully", data))
    .catch(error => console.error("Error submitting form", error));
  };

  return (
    <JSONSchemaForm schema={schema} onSubmit={onSubmit} />
  );
};

export default FormBuilder;
```

#### `backend/app/controllers/forms_controller.rb`
```ruby
class FormsController < ApplicationController
  def create
    form_data = JSON.parse(request.body.read)
    # Simulate saving to a database
    if form_data['name'].nil? || form_data['age'].nil?
      render json: { error: 'Name and Age are required' }, status: :unprocessable_entity
    else
      # Save logic here...
      render json: { message: 'Form submitted successfully' }, status: :created
    end
  end
end
```

#### `backend/config/routes.rb`
```ruby
Rails.application.routes.draw do
  post '/api/forms', to: 'forms#create'
end
```

---

### Note
Feel free to address the intentional bugs as you implement the solution. Good luck!