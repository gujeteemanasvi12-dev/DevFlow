# Frontend Development — DevFlow

## 1. Role Overview

The Frontend Developer is responsible for building the user interface of DevFlow using React.

The objective is to create a clean, intuitive and responsive interface through which developers can connect repositories, review generated workflows, monitor automation and view deployment results.

## 2. Primary Objective

Build the complete frontend experience that allows users to interact with DevFlow and access its features through a central dashboard.

## 3. Responsibilities

### Application Setup
- Set up the React application.
- Establish a clean and maintainable folder structure.
- Configure routing and reusable components.
- Set up styling and responsive layouts.

### User Interface Development
- Create the landing page.
- Build the main dashboard.
- Create repository connection and project selection screens.
- Build the workflow review and configuration interface.
- Create workflow execution and status views.
- Display deployment information and history.
- Create failure and error information views.

### Backend Integration
- Connect frontend components to backend APIs.
- Display repository and project information received from the backend.
- Display workflow execution results and security scan information.
- Handle loading states, API errors and empty states.

## 4. Suggested Frontend Structure

```text
frontend/
├── README.md
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── hooks/
│   ├── assets/
│   ├── styles/
│   ├── App.jsx
│   └── main.jsx
├── public/
└── package.json
```

This is a suggested structure and can be modified when required.

## 5. Expected Deliverables

- Functional React application.
- Responsive and navigable dashboard.
- Repository connection and project selection interface.
- Workflow configuration and review interface.
- Workflow status and history views.
- Integration with backend APIs.

## 6. Coordination

- **Backend:** API integration and exchange of project/run data.
- **Database:** Understanding the data required for dashboard displays.
- **GitHub Integration:** Repository connection and repository information.
- **Automation:** Displaying workflow execution results.
- **Docker & Snyk:** Displaying relevant security scan information.

## 7. Flexibility and Ownership

The responsibilities above define the initial scope, not strict limitations.

You are encouraged to:
- Suggest better UI designs and implementation approaches.
- Add components or features that improve the user experience.
- Modify the suggested folder structure when necessary.
- Identify missing frontend requirements.
- Propose improvements to the overall product.

Any changes affecting other components or shared interfaces should be discussed with the relevant member before implementation.

**You are responsible for the overall frontend implementation and its quality.**
