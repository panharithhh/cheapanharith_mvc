Lab 03: Implemented Feature Summary (Text Only)
This project has been extended to include three new features as required by Software Engineering Lab 03.

1. Email Domain Filter
View: A Text Field was added to the UI to allow users to input a domain (e.g., @university.edu).
Model: The StudentDAO was updated with a new query to filter the master student list based on the provided email domain.
Controller: The handleEmailDomainFilter() method captures the input and updates the main student TableView dynamically.
2. Failed Students Feature
Model: The StudentDAO includes a method, getFailedStudents(), which implements the business rule: returning all students with a GPA strictly less than 2.0.
Controller: The handleShowFailedStudents() method is responsible for calling the Model method and displaying the resulting filtered list to the user.
View: An action Button was added to trigger this filtering logic.
3. Switching Themes Feature
View (CSS): Styling was modularized into main-styles.css (for structure), light-theme.css, and dark-theme.css (for colors and variables).
Controller: The handleThemeSwitch() method dynamically manages the scene's stylesheets by removing the current theme's CSS file and adding the new theme's CSS file based on user input (e.g., a Toggle Button click).# cheapanharith_mvc
