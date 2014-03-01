## Version 0.2.0

* **Callbacks:** Structured way to perform actions when certain lifecycle events take place: create, update, delete, either for a specific object (say, on behalf of some controller code) or for all instances of a class.  
* **Friendly error messages:** Core Data error messages are... cryptic.  This would put a layer on top to make them easier to decipher.
* **Easier Validations:** Core Data lets you add simple validations on your schema, or custom ones in your model, but working with them in code is not easy or natural. This would create simple API for running builtin validations, and for defining custom ones.
* **Miscellaneous Features:** 
  * Model.relationship_description(:name) 
  

## Version 0.3.0

* **Plugin API/convention:** A straightforward way to add custom query functionality, additional validations, or setup, preferably without monkey patching.  

## Future

* **Manual Migrations:** Delaying this one because I have not found a reason to need it, so far, and as always I prefer abstractions from a real use case rather than speculative solutions.  If you have one and would like to tackle the issue, let's talk.

  