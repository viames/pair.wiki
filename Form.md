# Pair framework: Form class

The Pair Form class is used to build HTML forms easily.

A Form object contains objects that inherit from the FormControl class because all controls have many properties and methods in common, for instance "name" property or render() method.

To create a form, you can proceed in this way using a smart ActiveRecord method:

```php
<?php

use Pair\Core\Model;
use Pair\Html\Form;

class PersonsModel extends Model {

	public function getPersonFormByObject(Person $person) {

		// returns the Form object about a Person
		return $person->getForm();

	}

}
```

In this example, the most important features of the Person object are interpreted and materialized in the properties of the automatically created form. For example, for an [ActiveRecord](https://github.com/viames/pair/wiki/ActiveRecord) object, a boolean property will become a checkbox in the form.

To customize the form, you can individually indicate each control that will be part of it:

```php
public function getPersonForm() {
	
	// get all person groups
	$personGroups = PersonGroup::all();

	// start the form
	$form = new Form();
		
	// add to all controls the form-control CSS class
	$form->classForControls('form-control');
		
	// ID control is hidden
	$form->hidden('id');

	// add class default-select2 for JS event purposes
	$form->select('personGroupId')->options($personGroups, 'id', 'title')->class('default-select2');

	// a basic input text field		
	$form->text('address');

	// email form input type
	$form->email('email')->class('text-lowercase')->readonly();

	// set this input as required
	$form->text('sex')->value('male')->required();

	return $form;
		
}
```