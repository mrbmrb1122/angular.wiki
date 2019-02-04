**In general:**

* **Reactive forms** are more robust: they're more scalable, reusable, and testable. If forms are a key part of your application, or you're already using reactive patterns for building your application, use reactive forms.
* **Template-driven forms** are useful for adding a simple form to an app, such as an email list signup form. They're easy to add to an app, but they don't scale as well as reactive forms. If you have very basic form requirements and logic that can be managed solely in the template, use template-driven forms.

### Reactive Forms:
* **FormControl**:It is a class that tracks the value and validation state of a form control. 
* **FormGroup**: It is a class that tracks the value and validity state of a group of FormControl. 
* **FormArray**: It is a class that tracks the value and validity state of array of FormControl, FormGroup and FormArray.
* **FormControlName**: It is a directive that syncs a FormControl in an existing FormGroup to a form control by name. 
* **FormGroupDirective**: It is a directive that binds an existing FormGroup to a DOM element. 
* **FormGroupName**: It is a directive that syncs a nested FormGroup to a DOM element. 
* **FormArrayName**: It is a directive that syncs a nested FormArray to a DOM element. 