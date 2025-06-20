# **What is Specflow?**

Specflow is the C# implementation of Cucumber/Gherkin syntax, binding test code to human readable statements. It is most associated with Given, When, Then statements - but can also contain But statements,
___________

**Given Statements**
Given statements are "Test Set Up" steps. They contain information about the test user, page they start from, or some indication of the starting state of the data, application, etc.

**When Statements**
When statements are your actions - selecting items from drop downs, clicking buttons, entering text... etc. Anything that is required to get the application into the correct state to execute your check.

**Then Statements**
Then statements are your checks - usually the code behind these will contain one (or a sequence of) assert or should statements. On the whole we value tests for the presence of items, rather than their absence. E.g.:

_The button is blue > the button is not black._ 
Or 
_I see the Home page heading > I no longer see the log in heading_

Try to limit the number of "do not see" checks, as these are often time consuming as the system will wait & retry to see if an element becomes available.

**What about And/But/*?**
And, But or * statements are ways of writing multiple Given/When/Then statements with improved readability. 


```
When I log into the application
And I select the 'Registration' option from the home page


When I log into the application
* I select the 'Registration' option from the home page
```


For But statements, while the code structure is the same - the statements should focus on something 'negative'. They are much less common to see:

```
When I select the 'Registration' option from the home page
* I fill in the registration details
But the First Name field is blank
```
_________
# **Further Tips and agreements:**

## I log in to the application.... The user logs in to the application....
On WIS we currently code in first person and in the present tense. This means that we like:

<b>
When <font color="green">I log in</font color> to the application<br>
Then <font color="green">I see </font color>the home screen
</b>
<br><br>
More than
<br><br>

<b>
When <font color="red">the user logged into</font color> the application<br>
Then <font color="red">they should have seen</font color> the home screen
</b>
 

## _Sometimes... More is more!_


When designing your tests, follow the philosophy that:
We are less concerned about the possibility of repeating tests & more concerned about ensuring we have coverage.

API tests are exceptionally fast running compared to UI tests, so adding additional coverage at this level of testing has few ramifications when executing your tests.


## _What is the scope of a feature file?_


For API Testing, treat the feature file in the same way as in UI Testing.

For API Tests it is typically envisioned that the Feature will be the 'Controller'. 

Feature files in the solution should broadly match the DevOps Feature work items. 

_But..._
Consider the complexity of the file & the solution as you write your tests. Code that is easy to read and understand always takes priority over dogmatic adherence to standards.

Or, in short:
A Complex DevOps Feature == A folder in the solution
A Simple DevOps Feature == A Specflow Feature File.

## _Further notes:_

If the DevOps Feature is represented by a folder, then the feature files underneath it need to have a logical grouping. 
E.g. Patient_Search_Simple & Patient_Search_Advanced would exist under a patient search folder and this split is desirable. 
But Patient_Search_Set1, Patient_Search_Set2 feature files are not linked by functionality, thus aren't desirable.
________________

## Tips to improve the quality of scenarios and feature files:
The BDD format increases readability, but _only adds value where the quality of the specflow feature file is high enough to benefit from this readability_.

When coding Scenario Outlines, the test explorer box can become hard to navigate if many stories contain identical starts. 
E.g. "A WIS User uses the log in page of the application and supplies valid credentials" may be better expressed as "Valid credentials navigate user to home page for log in page" - meaning **the most valuable information is always displayed in the test explorer**.

_Too many then statements might be a sign that your test is doing too much:_
If there are many assertions in a single test, consider if your test should be split into 2 or more individual tests instead.


