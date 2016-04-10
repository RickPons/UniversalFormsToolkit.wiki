* * There are some conventions to show correctly the errors of the Form and enable the autoscrolling.

### * **Convention names**

All the controls inside of the AutoGenerator are named using this pattern:

For controls
* Student.Name = Student_Name
* Name=Name
* Student.Courses= Student_Courses
* Student.Age= Student_Age

For errors:

* Student.Name = Student_Name_Error
* Name=Name_Error
* Student.Courses= Student_Courses_Error
* Student.Age= Student_Age_Error

I needed to do something like this to show all the errors depending of the properties. If you want to enable auto scrolling in the ValidationSummary control you will need to pass a collection with all the errors like this.
```csharp
private async void Student_PropertyChanged(object sender, PropertyChangedEventArgs e)
        {
            if (e.PropertyName == "Validations")
                return;
            var result = await Validator.ValidateAllAsync();
            if (result != null && result.IsValid)
            {
                Validations = new ObservableCollection<AutoGenerateForm.Uwp.Models.ValidationModel>();
                return;
            }
            var errors = new List<AutoGenerateForm.Uwp.Models.ValidationModel>();
            if (result != null && result.ErrorList!=null && !result.IsValid)
            {
                foreach (var item in result.ErrorList)
                {
                    var error = new AutoGenerateForm.Uwp.Models.ValidationModel();
                    var property = this.GetType().GetProperty(item.Target.ToString());

                    if (property != null)
                    {
                        var displayAttribute = AttributeHelper<DisplayAttribute>.GetAttributeValue(property);
                        error.Label = displayAttribute?.Label;
                    }
                    error.ErrorMessage = item.ErrorText;
                    error.ParentPropertyName = "";
                    error.PropertyName = item.Target.ToString();
                    if (item.Target.Equals("SelectedCourse"))
                    {
                        error.PropertyName = "Courses";
                        error.ParentPropertyName = "";
                    }
                   
                    errors.Add(error);
                }
            }
            this.Validations = new ObservableCollection<AutoGenerateForm.Uwp.Models.ValidationModel>(errors);
        }
```
