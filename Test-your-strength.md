# 1.Write a "Choose your own adventure" or similar text application 
**Skills used:
Strings, Variables, Visual Studio/IDE.**

Create a "Console Application" with visual Studio. Using methods such as:


```
Console.ReadLine(); //Something that the user will type
Console.WriteLine("Something to write to the console");
```
Try assigning variables and calling them back using statements like:

```
Console.WriteLine("Hello, what is your name?");
string yourName = Console.ReadLine();
Console.WriteLine($"Hello, {yourName}");
```

_Extend your application/knowledge:_
How about using if or for statements to implement some further logic? Don't worry too much on how useful it is - just on completing the underlying logic (e.g.
```
string title = "";
if(yourName=="Chris"){title="Mr"}
else if(yourName=="Liz"){title="Mrs"}
```
How about doing some basic checks and using the ```bool``` type? 
```bool isCorrectAnswer = false;
Console.WriteLine("What was the name you entered?");
string answerToQuestion = Console.ReadLine();
if(answerToQuestion == yourName){Console.WriteLine("That is the correct name")}
else {Console.WriteLine("That is not the correct name...");}
```
_____________________________
# 2. Create a calculator/arithmetic application: 
**Skills used:
Integers, Variables, Visual Studio/IDE.**
```
int numberOne = 1;
int numberTwo = 2;

int timesResult = numberOne*numberTwo;
Console.WriteLine(timesResult.ToString());
```

_Extend your application/knowledge:_
How about adding some randomness to the numbers - and converting the values between string and int?
Random randomGenerator = new Random(); might look like gibberish to start with, but try writing that at the top of the application and then instead of supplying 1 or 2 for numberOne/numberTwo, supply randomGenerator.Next();
Have a think about "Random" - the way we use this as a random generator is actually the same way we use Pages in the WIS automation framework!
Try writing your own methods too - something like 
```public int AddNumbers(int first, int second){
int result = first+second; 
return result;}
```
_____________________________
# 3. Write an NHSNumber Generator:
**Skills used:
Strings, integers, Variables, Visual Studio/IDE.**
This will be a more complex test of your skills. Read the following page, which outlines the rules for an NHS Number's validity:
https://en.wikipedia.org/wiki/NHS_number

You will need to perform a calculation on each of the first 9 numbers in the NHS Number, then calculate the final number 

_Extend your application/knowledge:_
Try generating random valid NHS numbers, or a list of many NHS numbers.
There are a lot of ways to do this - you could try taking a string input from the user & then splitting the string, parsing it as an integer and then calculating if the number supplied was valid or not!

________________________
# 4. How about trying some Selenium?

If you're ready to start trialling out using C# with Selenium, then use a public site like google, or maybe try the following which has a neatly laid out set of web elements:
https://testingexamples.github.io/

When using Selenium, remember that the types like ```By howToFindSomething``` or ```IWebElement textBox``` define instructions for how to find something on a page, or the element itself - which is conceptually the same as ```int someNumber``` or ```string someText```. See other pages for selenium training resources.