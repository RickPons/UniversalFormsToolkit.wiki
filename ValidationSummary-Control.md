Summary control is very useful when you want to show all the errors of your form, I decided to separate this control to work outside of the AutoGenerator because you will have more flexibility to put this control in another places of your view and customize your form layout.


*### ## ** ValidationCollection **
  This is an ObservableCollection<AutoGenerateForm.Uwp.Models.ValidationModel> you must create a new instance o this  collection to pass all the errors to the control.


* **### AutoGenerator**
Dependency property that you need to attach the current AutoGenerator that you want to show the errors.


* **### Auto Scroll support**
ValidationSummary Control has an useful functionality "Auto Scroll" with this feature the user will navigate to the control that has some error auto scrolling the AutoGenerator and set focus automatically.
There are some conventions to follow to enable this behaviors.
Please read Conventions to know more.
