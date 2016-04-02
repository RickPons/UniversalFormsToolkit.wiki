# # # Welcome to the UniversalFormsToolkit wiki!

Build forms with UniversalFormsToolkit is fast and easy.
If you have experience with DataAnnotations used in EF or Code First this small framework follows the same path.

You can build your forms just decorating with annotations your class and the framework will do the hard work for you.

Here is the description of all the attributes are supported in this release:

### # Annotations

* **AutoGenerateProperty**
  
  The framework will get all the properties that are decorated with this attribute and it will draw it.
   
* **AutoIncrement**

  This attribute must be used with IsNumeric attribute to draw a NumericUpdown control and set the step of the increment

* **DecimalCount**


  This attribute must be used with double or decimal properties and IsNumeric to replace the control with NumericUpdown instead TextBox
 
* **Display**

  Use this attribute to set a custom display name to the property.

* **DisplayMemberPathCollection**

  DisplayMemberPathCollection works almost the same like DisplayMemberPath in xaml, you need to write the Path property to show in the combobox please see the examples.

* **IsEnabled**

  Make your property ReadOnly

* **IsNumeric**

  When you have a double, int or decimal property you can decide if this property will use a NumericUpDown or TextBox

* **IsSuggestionEnabled **

  (Coming soon)


* **IsVisible**

  Show or hide your property. Supports binging, you can specify the name of the bool property to hide or show your property from the ViewModel if you are using MVVM pattern

* **MinMaxSize**

  Set the width and height of the textbox property. This attribute is very useful if you need to set an exact width and height of your control 

* **Multiline**
 
  Allow to use multiline in string properties
 
* **PropertyOrder**

  Set the order of the property in your form

* **Range**

  Min and Max values for the NumericUpDown control

* **SelectedItemCollection**

  Use this attribute when you will bind the selected item with some property in your collection. Please see the examples

* **Subtitle**

  You can use this attribute to draw a subtitle very useful when you need to split your form in some groups or sections.

