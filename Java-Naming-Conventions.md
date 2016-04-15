# Java Naming Conventions
The section below contains naming conventions for packages, class names, directory paths and public method names that apply to new applications. 

Meaningful names are important for maintaining understandable and high-quality code. Developers should take the time to choose names that are descriptive and unambiguous.

Except for user-defined constants, all identifier names should be written as a mix of upper and lower case letters. This coding standard uses the following rules for formatting identifier names:


## Variables	
* Variables are in mixed case with a lowercase first letter. Internal words start with capital letters.

* Variable names should not start with underscore ‘_’ or dollar sign ‘$’ characters, even though both are allowed.

* Variable names should be short yet meaningful. The choice of a variable name should be mnemonic- that is, designed to indicate to the casual observer the intent of its use. One-character variable names should be avoided except for temporary "throwaway" variables. Common names for temporary variables are i, j, k, m, and n for integers; c, d, and e for characters.  

* **No instance variables should be declared as public; getters and setters should be preferred**.

### Examples
* int myInteger = 0; 
* String xmlDoc = 0; 
* float price = 0;

## Packages	
* The prefix of a unique package name is always written in all-lowercase ASCII letters and should be one of the top-level domain names, currently com, edu, gov, mil, net, org, or one of the English two-letter codes identifying countries as specified in ISO Standard 3166, 1981.

* Subsequent components of the package name vary according to an organization's own internal naming conventions. Such conventions might specify that certain directory name components be division, department, project, machine, or login names.

* The prefix for an CA/CST package will be (for example) gov.state.ca1.portal.

### Examples 
* gov.state.ca1. 
* Interface.daos 
* gov.state.ca1.generic.captureapplet.app 
* gov.state.ca1.generic.interfaces


## Classes and Enumerations	
* Class names and enumeration names should be nouns, in mixed case with the first letter of each internal word capitalized. Try to keep your class names simple and descriptive.

* Use whole words. Avoid acronyms and abbreviations (unless the abbreviation is much more widely used than the long form, such as URL or HTML).

* Acronym should be capitalized.

### Examples
* class ReqReqDAO 
* class ResReqHome


## Constants (user defined)	
* Capitalize all letters in each word.

* Use underscores in place of spaces.

### Example
static final int MIN_WIDTH = 4;


## Methods	
* Methods should be verbs, in mixed case with the first letter lowercase, with the first letter of each internal word capitalized.

* Variables in methods should be public only at last resort; getters and setters should be preferred.

### Examples
* public int getData(); 
* public void setData(int data);
* public boolean isSelected();

