### Manual Usage Tests 

(all possible modes of invoking functionality by menu/keyboard:)

## Tests on Diagrams
* General
  * Check Diagram <-> Tree <-> Model
    * Create Class: [CreateClassTest](CreateClassTest)
    * Create Class with name Clash: [CreateClassNameClashTest](CreateClassNameClashTest)
    * Create Class with invalid name: [CreateClassNameInvalidTest](CreateClassNameInvalidTest)
    * Rename Class: [Rename ClassTest](RenameClassTest)
    * Rename Class with name Clash: [RenameClassNameClashTest](RenameClassNameClashTest)
    * Rename Class with invalid name: [RenameClassNameInvalidTest](RenameClassNameInvalidTest)
    * Delete Class: [DeleteClassTest](DeleteClassTest)
  * Repeat with Attributes and Operations accordingly (7 + 7 = 14 Tests)
* Multilevel
  * Class Levels
    * Create class on given level [CreateClassOnLevelTest](CreateClassOnLevelTest)
    * Instantiate class
  * Attribute Levels
    * Add intrinsic attribute
    * Instantiate to given level
    * Access on instatntiated level
    * Try to access on intermediate level (must fail)
    * Rename attribute
    * Add/Rename attribute with name clash on other level
  * Method Levels
  * Delegation

Test saving/loading of system images

Test saving/loading of projects

Create, rename, delete class

Create, rename, delete attribute

Create, rename, delete operation

Create, rename, delete association

Create, rename, delete package

Open XMF Files and compile

Create XMF file (from given template), save, compile

Test code snippet(s) via command line

Load prepared model, XTools def., and instance model from files


### Manual Modeling Tests

Create test model Order Demo [Order OrderPosition Customer Product, Summen über Inst.]

Create test model ITML


### Automatic Tests (present results as "green", "red")

expression to test operator precedence

calculate (1-a)

- * - = -

call garbage collector explicitly

generate big sequence and sort

generate big class diagram and check some operations