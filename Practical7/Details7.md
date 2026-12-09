Title: Student Registration Form with Validation

Aim: To create a student registration form with HTML validation attributes to ensure that users enter information in the correct format.

Theory:

Form validation is the process of checking information entered by users before accepting or submitting a form. It helps ensure that the information is complete and follows the required format. Validation reduces incorrect entries and improves the accuracy of collected data.

HTML provides several built-in validation attributes that can be applied directly to form elements. The required attribute makes a field compulsory, meaning that the form cannot be submitted if that field is left empty.

The minlength attribute specifies the minimum number of characters allowed in a text field, while maxlength specifies the maximum number of characters. These attributes can be used to control the length of a student's name or password.

The email input type checks whether the entered value follows a standard email address format. The pattern attribute allows developers to define a specific input format using a regular expression. For example, the pattern [0-9]10 can be used to require a ten-digit phone number.

The min and max attributes specify the permitted numerical range. In this practical, they are used to restrict the student's age between 17 and 30 years.

These validation attributes help users enter information correctly and reduce the possibility of incomplete or incorrectly formatted form data.
