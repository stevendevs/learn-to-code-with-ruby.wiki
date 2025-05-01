# sección 3: variables

## 32. variables

Welcome to the next section of the course.

In this section, we'll learn about variables in Ruby.

So let's get right to it.

What is a variable?

A variable is a name that we choose and assign to an object within our program.

So a variable is simply a contextual reference to an object.

It is a name or identifier that provides context as to what something is within our program.

So far, whenever we've worked with any ruby objects like integers or floating point numbers or strings,

we've simply written them inline and combined them with things like the puts method.

But that doesn't always provide clarity or context as to what that value represents.

If you see a number like 31in a program that doesn't tell you anything in comparison, a variable is

a name that we can assign to an object.

So a variable like age might better communicate what 31 represents in your program than simply the number

31 by itself.

And the same rule applies to any other value within our program.

So a variable is just a name that we choose and assign to an object within our program.

So variables are sometimes called pointers or identifiers just because they point to or identify some

object in your program that has significance or importance.

You do not have to create a variable for every value within your program.

Quite the opposite.

You identify the values that matter and then you use a variable to provide a name for them, a human

readable name that can provide explanations to yourself and to other developers reading your code on

what that name represents.

Now, as the name implies, a variable is subject to vary.

That means it is subject to change over the course of a program's execution.

You can use the same name like age, but the value that it is referencing can change.

So maybe age can start out as the value 31 and then age can become 35 and then 40 by the time your Ruby

file is done running.

But regardless, the point of a variable stays the same.

The variable simply names an object.

The variable itself is not an object, it's just a placeholder or reference or name for an object within

your program.

So here's what that syntax looks like.

On the right hand side, the variable name is up to us and we write it on the left hand side of an equal

sign.

So here, for example, I am creating a variable called name, and I'm assigning it to be the string.

Boris And so what that means is if we want to use the variable name later throughout our program, it

will be a reference to the string.

Boris And we don't have to rewrite Boris over and over again because we have assigned it a contextual

variable that is called name.

Same rules apply on the next line.

Here I am creating a variable called age, and I'm assigning age to an initial value of 31.

What age is over?

The course of the Ruby program can vary.

Age can become 25 and then 35.

And actually in Ruby, which is dynamically typed, what that means is in Ruby, you can actually assign

a variable to a value of a different data type.

So age can begin as the value 31, then it can become a string, then it can become a floating point

number.

That's not necessarily a good thing from a program design perspective, but it is technically possible

in Ruby.

So what a variable's value is can change throughout a program, and even the data type of those values

can differ, but the functionality remains the same.

It's just a name that we are assigning to a value or several values over the course of the program's

execution.

It's important to understand in the syntax that Ruby is going to interpret the right side of the equal

sign first.

So if we look at this last example, we have cost equals 399 plus 499.

Ruby is going to focus on the right hand side first, figure out the evaluation or the expression.

And once it gets the final result, that's what it's going to assign the variable name to.

So in this case, Ruby is going to first add 399 with 499.

And once it has that final floating point value, that's what the name cost or the cost variable, in

other words, is going to be assigned to.

And then if you want to use cost later on in your program, it's going to be equal to that original

floating point that is the sum of those two values.

So whatever is on the right hand side is evaluated first.

Okay, But these names are up to us.

Name, age and cost are the variables in this sample ruby code.

Okay, so here's a couple of rules regarding variable syntax and things like that.

Variable names should start with a lowercase letter or an underscore like name, age or underscore info.

They're up to us.

Variable names can only contain letters, numbers or underscores, so stay away from special characters

on your keyboard.

Variable names cannot contain spaces.

Space spaces will throw Ruby off.

So your variable name has to be just one clump of letters.

And we're going to talk about how we can solve problems like multiple words in our variable names in

just a second.

Variable names are also case sensitive.

What that means is that the capitalization and the lowercasing of characters matters.

A variable called age with a capital A is a different variable for Ruby than an age variable with a

lowercase letter A.

So you have to be careful when you're writing a variable name out because Ruby will take it literally.

In general, though, you should avoid using identical variable names throughout your program that differ

in capitalization.

That's just asking for trouble.

Just figure out the best way to name something and give it a name.

And then you shouldn't have to reuse that name for anything else throughout your program.

You should try to describe to constructs.

And even if two constructs are very similar, that doesn't really mean that they're the same thing.

And you should strive to find two distinct names that describe those two constructs rather than reusing

the same variable name for both.

And these are just practices that will get better at and we'll talk about as we actually start writing

more Ruby code.

All right.

I also wanted to introduce Snakecase formatting.

This is a visual way that we can format variable names that include multiple words.

So what we do is we separate every subsequent word with an underscore.

So on the right hand side, you can see if we wanted to create a variable in our program, like my favorite

holiday, if we clumped all those letters together, it would become much more difficult to read.

So what we do as developers is we put an underscore between every subsequent word.

So at the end of my before favorite, we put an underscore and then between favorite and holiday, we

put an underscore and that is still one variable that there's no spaces in here.

We just use underscores to break it up.

That is not a technical requirement in Ruby.

It is just a common community standard to make your code readable and you should follow it so that other

Ruby developers like working with you, right?

So developers call this format snakecase because it sort of resembles a snake kind of slithering, kind

of has the ups and downs, if you will, of a snake.

So that's where the name comes from.

But that's all that snake case formatting means.

It's a way to name things that have multiple words by separating those words with an underscore.

Okay, we do not need an underscore at the beginning or the end, just in between different words.

All right.

And finally, there are 40 plus reserved keywords in Ruby.

And all that means is Ruby just has certain names that are built into the programming language by default.

So a perfect example is our methods like puts or print, right?

These are names that are available to use within our program.

So it's generally a bad idea to use these keywords as variable names because we might accidentally overwrite

a piece of Ruby functionality.

So just like we saw the syntax a couple lessons ago with assigning name equals Boris, that's totally

fine, but you don't want to assign something like puts or print to a value.

You don't want to use a variable name of puts or print or any one of Ruby's other reserved keywords,

because you might accidentally overwrite Ruby's built in functionality, and this is not necessarily

going to be a problem that you run into frequently.

It's just something to watch out for.

There's not that many words in Ruby.

There's only 40 and you don't have to memorize all of them right now or anything like that.

It's just as you get accustomed to more ideas in Ruby, just remember to yourself, okay?

This is something that serves a purpose in Ruby.

So I don't ever want to call a variable with that keyword that I now know exists in Ruby.

And generally you should be fine.

It's not a big thing to worry about.

All right.

So to summarize, a variable is just a name that we assign to an object in our program and or multiple

objects, because the value of a variable can value and a variable simply exists to provide context

and clarity and explanation to what that value represents.

So we can explain to somebody reading our code what this integer means, what this floating point number

means, what this string means, etcetera.

Right?

And in the next lesson, we're going to dive into vs code and practice these ideas in action.

So with that, that's all there is to cover in this lesson and I will see you in the next one.


## 33.Declaring variables

In the previous lesson, we learned about variables in Ruby, and in this lesson I want to practice

declaring them within an actual Ruby file.

So the syntax, as we know, is going to be choosing a variable name that is up to us, then an equal

sign and the value that we want to assign to that variable goes on the right side of that equal sign.

So, for example, maybe I want a program where I am going to represent my age.

My age is a number, so I can create a variable called age like so.

Then provide an equal sign.

And then the value that I want to age to represent throughout my program.

So let's say 31.

So you'll notice the convention I'm following is I am providing a space on both sides of the equal sign

that is not technically required, but once again is considered best practice just because it makes

your code a little bit easier to read.

You'll notice these kinds of patterns apply in general across Ruby.

For example, when we have a plus sign or a minus sign, we add that spacing.

Same thing goes here with the equal sign.

It just makes it easier to read this line.

So now we have created a variable called age within our program.

So if we use age at any point moving forward, age will be equal to 31.

So for example, if I just puts the value of age right here, we're not going to get the character's

age on the right.

This is not a string of age.

Rather, we are asking Ruby to output the value of the age variable, the value that that age name represents.

And that, of course, is going to be equal to 31.

That's what we're going to get on the right hand side.

All right.

That's all a variable is.

It's just a name.

So, for example, I can declare a variable literally called name and assign that to my first name,

like so here's Boris.

And let's say on the next line, I can declare another variable.

This time around, we'll use the Snakecase formatting.

So we'll provide an underscore between subsequent words.

And if I want a variable for my last name or a variable called last name, I can do something like this

last underscore name, then an equal sign and let's come up with a fake class name like Danger.

And now we have a name variable and a last name variable, and the same rules apply.

So if I want to output name, we're going to get Boris on the right hand side.

And if I want to output last name on the next line, we're going to get danger on the right hand side.

That's all a variable is.

It's a reference to some value.

Now when we're simply outputting these values to the screen, that makes sense.

It becomes a little bit more tricky or can be confusing, at least when we start using these variables

as regular values throughout the program.

So, for example, if I do something like this puts age plus seven, right?

Some people might get a little bit confused because they see seven being added to a name, right?

And they might get confused because they might think age is a string or something like that.

Age is not a string.

Age is a variable.

It is a name or reference for the value.

31 So all we're asking Ruby to do here is to substitute whatever age is right here and then perform

an addition operation.

So you can almost think of it like a find and replace.

Whenever Ruby sees the variable, it replaces it with whatever value it's supposed to reference.

So this evaluates to 31 plus seven because that's what age is currently.

And so what we see output is going to be the sum, which is 38.

All right.

Same rules apply for strings.

Let's say, for example, that I wanted to concatenate these two strings together we can do something

like this puts name plus last name.

Remember, that name is not a string.

Well, it is, but it is a variable that is referencing a string.

So what we're going to get output here is going to be Boris Danger.

We're not going to get name concatenated with last name.

Those are just the variable names that we've assigned.

We're going to get the values that those variables represent.

Boris and Danger concatenate it together using the concatenation operator, which is the plus sign.

Now you'll notice Ruby is very literal, so it's going to not put any spaces between those two variables.

It's just simply going going to concatenate danger to the exact end of Boris right here.

All right.

So why are they called variables?

They are called variables because they can vary over the program's execution.

So, for example, I can take my same variable of age.

And once again, using the equals sign, I can assign it to something totally different.

Later on in the program, for example, I can assign age to 35 and moving forward after line 12, that

is what age is going to be equal to.

So throughout this point, during this execution, age is still going to be equal to 31.

It is only here that it becomes 35.

And moving forward, if I output age afterwards, you'll notice age is going to be 35 starting after

line 12.

Right?

And that is why it is called a variable.

And that is because the value that it references or represents can change or vary over the course of

the program's execution.

Right.

So that should hopefully make sense.

And we can also use a variable in a new expression.

For example, I can say something like age in ten years and assign that new variable right here to age

plus ten.

So I'm going to take a value right here, which is 35, add ten to it to get 45, and then assign that

new value of 45 to this new variable called age and ten.

Years.

Once again, the trick here is to always focus on the right hand side of the equal sign first.

So Ruby is going to say, let me focus on this.

First age right now is equal to 35.

I'm going to add ten to get 45.

And that is the final evaluation of the right hand side, which is what the age and ten years variable

is assigned to 45.

So right here, if I output this, you're going to see 45 on the right hand side.

Another syntax that you might see that is going to be a little tricky is that you can reference a variable

on both the left hand side and the right hand side of an equal sign.

So for example, right here we simply reassign age to 35.

That is proof that what age is can vary throughout the program, but we can also do something like this.

I can say age equals age plus seven, right?

And if this is confusing, just remember that rule of focus on the right hand side of the equal sign,

because that is what Ruby is going to evaluate first.

So the way this line is going to work is Ruby says, what is age plus seven equal to?

Well, at this point in the program's execution, age is equal to 35.

That is the last assignment of age right here.

Just because we used it in this expression doesn't mean anything.

This is a new variable.

So age is still 35.

We're going to add seven to get 42, and then we're going to reassign the age variable from its value

of 35 to now be 42.

So this logic gets evaluated first and then we take the result and assign it back to the age variable.

It can be confusing for beginners because they see age equals age and they get confused.

Just remember that this is the first thing that runs.

Then we get the final evaluation and that becomes the new value of the age variable.

So now age after this should be 42 and we'll see that right here.

Okay.

And then the final thing I want to show you to close this lesson off is the idea of dynamic typing in

Ruby.

And that simply means that a variable can store values of different types.

So in this case, age started out as an integer, then it continued to be an integer throughout the

program, so the value changed, but the data type of that value did not.

However, we are welcome.

Technically speaking, to have a variable store values of different types throughout a program's execution.

So for example, I can have a variable here called chameleon and chameleon can start out as an integer.

And then let's say I can assign Chameleon to be a string, like some random text.

And then finally I can assign Chameleon to be a floating point value like 3.14.

And if I output Chameleon at the very end of the program, it's going to be a reference to the most

recent assignment, which is 3.14.

But notice that Ruby did not raise an exception or throw any kind of error from this kind of code.

This kind of code is not going to be valid in other programming languages, in other programming languages.

They might require that a variable have a consistent data type over its existence.

So the value can vary, let's say from 24 to 30.

But in other programming languages, the language might say it needs to stay an integer.

You can reassign it to a new value, but you can't just assign it to a string or a floating point or

a totally different data type.

In Ruby, it's much more flexible and open, so you are welcome to assign a variable to a value that

is of a totally different data type from what it started from that is technically permissible.

With that said, I would say it's not generally a good idea from a design principle perspective, because

if you're assigning a variable to a value of a different type, you're probably trying to use the same

variable to represent two different concepts.

You might think that they are related to each other or the same thing, but if there are different data

types, they're probably not.

There's probably some nuance or complexity or difference between them.

That means that they represent different things.

It's unlikely over the course of a program that something will be a string and then become an integer.

Usually that integer is a different concept and you probably want to give it a different name, which

means a different variable.

So while code like this is technically allowed in Ruby, it's probably not a good idea in your program

if you have code like this throughout.

All right.

But it is allowed.

All right.

And that's all there is to cover in this lesson.

We simply declare variables by choosing a name of our choosing, then an equal sign.

Then the value that we want to assign to that name, to that variable.

A variable's value can change over the course of a program.

A variable can be referenced in places such as a new variable assignment, right?

A variable can change its type as well.

Over the course of execution, everything is valid.

A variable at the end of the day is just an identifier.

It provides context.

As to what something represents.

31 means nothing.

Age is a human readable name that we assign to that 31 to provide significance.

To explain what this means as our program runs.

And a variable, of course, is welcome to change over the program's execution.

It can vary, and that's where it gets its name from.

That's all there is to cover in this lesson.

So I will see you in the next one.
```
age = 31
puts age

name = "Boris"
last_name = "Danger"
puts name
puts last_name

puts age + 7 # 31 + 7
puts name + last_name

age = 35
puts age

age_in_ten_years = age + 10 # 45
puts age_in_ten_years

age = age + 7 # 42
puts age

chameleon = 24
chameleon = "Some random text"
chameleon = 3.14
puts chameleon
```

### Coding Exercise Solution: Variable Declaration

```
# Declare a season variable and assign it a string of "Fall".
# Output the value of the season variable to the screen.
season = "Fall"
puts season
 
# Declare a hard_math variable and assign it the sum of 3, 4 and 5.
# Output the value of the hard_math variable to the screen.
hard_math = 3 + 4 + 5
puts hard_math

```

## 35. Exceptions: NameError

At the end of the previous course section, we introduced exceptions in Ruby.

An exception is just an error.

It occurs whenever Ruby cannot understand or process some bit of code in your program.

And we talked about the idea that errors are nothing to be scared of.

They are a normal part of programming and what we want to do is force ourselves to encounter errors

so that we can learn from our mistakes and observe the output that Ruby gives us and take something

away from it.

So in this lesson, I want to introduce another exception in Ruby called Name error.

You'll notice all of these exceptions are going to follow a consistent naming scheme.

So in the previous section we introduced the type error.

This is the name error.

So it's typically going to be some kind of prefix followed by the word error.

So in the case of name error, Ruby raises this exception whenever it cannot find a name that we are

referencing in our program.

So for example, we talked about variables in the previous lesson.

Let's say I tried to output the value of a variable that I did not declare yet.

For example, here is a variable called favorite food, and obviously we didn't create this variable

yet.

We didn't assign it using an equal sign and any line before line number one.

So when we run this file, Ruby is going to say, I don't know what favorite food is.

And you'll see right here it's going to say undefined local variable or method favorite food.

And here is the specific error.

It is a name error.

Favorite food is a name within our program that Ruby cannot find.

Ruby cannot find that name, so it doesn't know what it is and it complains.

Now, the most common way you're going to encounter this error is whenever you have a typo.

So, for example, let's say I do declare a favorite food variable and I assign it to a string like

sushi, let's say later on in the file, like 100 lines down, I'm trying to output the value of favorite

food and I forget that it has an underscore, so I may write favorite food like so remember, Ruby is

very literal, so it cares about case sensitivity.

It cares about spacing, it cares about underscores.

This favorite food variable is totally different from this one because this one does not have the required

underscore.

So this name of favorite food without an underscore does not exist anywhere in our program, and thus

we're going to get the exact same error.

Ruby is going to say, I don't know, this undefined local variable favorite food.

It's a name error and it's going to show you where it occurs.

Another cool feature of Ruby is it's going to give you this helpful output where it's going to say,

Hey, did you mean this thing?

Favorite food?

That's something I do know about because by the time Ruby reaches line three, it has registered favorite

food on line one and knows that that option exists.

So typically you're going to run into a name error when you make a typo.

Once again, nothing to be scared of.

You're just going to see an output like this in your console.

So just read it, evaluate it, and then make the required fix like so.

And then everything goes back to being normal.

All right.

So that's all there is to cover in this lesson.

And I will see you in the next one.


```
favorite_food = "Sushi"

puts favorite_food
```

## 36. Parallel Variable Assignment
In this lesson, we'll learn how we can assign multiple values to multiple variables on the same line.

So it's a little bit of a shortcut and it is called parallel variable assignment.

So let's say I have three variables A, B and C, and I want to assign them to the values ten, 20 and

30 respectively.

So knowing what we currently know, we can write code like this here is variable A being assigned to

the value ten.

Here is the variable B being assigned to the value 20 and then the variable C being assigned to value

30.

And we can output these values to confirm that these variables have been properly assigned, we can

do the puts method and as a reminder, we can actually use commas to separate multiple entries that

we would like for puts to output for us.

So we could simply write this as puts a comma, B, comma c, and I am adding a space after the comma

that is not technically required, but it makes this easier to read.

And all this tells Ruby is output the values of these three variables and put a line break after each

one.

So we're going to see ten, 20, 30 on the right hand side.

So here is what the shortcut looks like.

What I'm going to do is still use an equals sign because that is the assignment operator.

That is what actually designates a value for a name like a variable.

But this time around, on the left hand side of the equal sign, I'm going to declare all of my variables

and separate each one with a comma.

I'm going to do that all on the same line.

So if I want three variables A, B and C, I'm simply going to write them out, just like I did here,

separated by a comma.

And then I'm also going to add a space just to make it more readable.

So a then a comma and a space B, then a comma and a space C and this allows me to define three variables

A, B and C, So on the right hand side of the equals sign, I'm going to assign the same number of

values.

And for the values, I'm similarly going to separate them with a comma.

So if I have three variables on the left, then I need three values on the right hand side of the equal

sign, separated by commas.

So this time around I'm going to do ten comma space, 20 comma, space 30.

So as many values as you have right here on the left is how many values you should have right here on

the right.

So three variables being assigned to three values.

And the way it's going to work is sequentially.

So because A is first in line, it's going to be assigned to ten, which is the first value on the right

hand side, B is second in line on the left, so it will be assigned to the second value in line on

the right, which is 20 and C the third value in line on the left or the third variable in line, to

be more precise, will be assigned to the third value on the right, which is 30.

So now if I output A, B and C, once again you're going to see we get the exact same result.

So this is just a little bit of a shortcut in two lines.

We can accomplish what we did in four and just makes the code a little bit cleaner.

Typically you'll see the syntax when these variables are directly connected to each other in the sense

that they share something in common or are related to the same construct.

If they're three totally random variables that have nothing to do with each other, it's probably a

good idea to write them out like this because it kind of better communicates that they're separate and

independent.

Whenever you bundle things up like this, it's usually to communicate that these things are directly

related to each other.

All right.

That's all there is to cover in this lesson.

So I will see you in the next one.

```
a = 10
b = 20
c = 30
puts a, b, c

a, b, c = 10, 20, 30
puts a, b, c
```
## 37. Swapping Variable Values
In this lesson, I want to show you how we can swap the values of two variables.

In other words, if we have two variables, how can we take their respective values and flip them around,

Reverse them so that one variable is holding the other variable's value and vice versa?

So let me show you what I mean.

What I'm going to do is declare two variables A and B, and I'll just assign them to arbitrary values.

So here's a assign to one and here's B assigned to and I'm just going to output the value of A and B,

and you can see we get one and two.

So what I want to do here is to swap these variables and the respective values.

So I want a to be equal to two and B to be equal to one.

And I can do this all in one line in Ruby.

So we're going to utilize the syntax that we wrote in the previous lesson where we assigned multiple

variables to multiple values on the same line.

As a reminder, we simply separate both the variables and the values with commas.

So we're going to stick with A and B here.

So we're going to say A comma space B, so that's going to create or reassign two variables.

And now what I want to do is provide their respective values in order on the right hand side.

And remember, the right hand side is going to be evaluated first.

So if I want a to be equal to two, I need to provide a value here that currently represents two at

this point in the program's execution.

And that variable or that value is going to be B, then I'm going to put a comma and then the value

A, So you'll notice these sides are the inverse of each other.

And the reason this is going to work is once again because Ruby evaluates the right side of an expression

first, the right side of an equal sign.

So if we completely ignore this section and just think about what B comma A means, it means take the

value of B and then follow it up with the value of A, So the current value of B when this line runs

is two, and then the value of a is equal to one.

So that is what the right hand side evaluates to.

It's the values two and one in order.

And we're going to assign the variables A and B to these two numbers in sequence.

So A becomes two and B becomes one.

So after we perform that line, we are going to swap the values of the original variables A and B began

as one and two, and after this line, A and B are going to reverse or flip or swap to be two one.

So A is equal to two and B is equal to one.

And this can be a helpful technique.

Sometimes when you have variables and you want to flip their values without needing to create a third

variable to hold an original value, you can basically kind of take their values and invert them or

swap them in a single line.

It's one example of syntax that Ruby offers us that allows us to accomplish something like this in a

very elegant manner.

All right.

So once again, we write our variable names on the left hand side and then an equal sign.

And then we want to write their assignments or their values on the right hand side, and that's going

to be evaluated first.

So if we want to reassign A and B to their inverse, we simply write B and A, that's going to evaluate

to their original values and that's what we're going to assign A and B to on this line.

It's still the exact same variable principles that we've talked about in this section.

We're still coming up with a name, in this case A and B, though we are assigning to a value, we're

just being more creative with our use of where are these values that we are assigning coming from.

All right.

That's all there is to cover in this lesson.

So I will see you in the next one.
```
a = 1
b = 2
puts a, b

a, b = b, a # 2, 1
puts a, b
```

##  38. Assignment Shortcuts
In this lesson, I want to introduce some helpful shortcuts that are available in Ruby whenever we are

assigning a value to a variable.

More specifically, this applies to situations where we have a variable and we want to do something

to its value.

And once we do that something and we get back a result, we want to take that result and assign it back

to the original variable name.

So let me show you an example.

Let's say I have a variable like a and I'm going to assign it to the value ten.

And what I want to do is I want to add five to this value.

And afterwards I want to take the result and assign it back to my A variable.

So we introduced one way to accomplish this a couple lessons ago.

We could simply write a equals A plus five.

And again, the reason this syntax is going to work is because Ruby always evaluates the right hand

side of an equal sign first.

So it's going to say, what is a plus five equal to it's ten plus five.

That is equal to 15.

And after Ruby completes that evaluation, it's going to assign a to 15.

And a after line number two is going to be equal to 15.

So what did we do here?

We performed an operation on a variable's value.

We took the result and we assigned it back to the variable.

A So because this is such a common operation in Ruby, there are shortcuts available for things like

this.

So let me show you how we can accomplish the exact same result as we have on line number two, but with

even less code.

It looks like this.

So I'm going to comment out this line.

And then on the next line I'm going to write the syntax.

We're going to start with the variable, which is a and then rather than simply writing equals by itself,

I'm going to use this special syntax, this special shortcut, which is plus equals, then a space and

a value like five.

So what this means on line number three is the exact same thing as line number two.

It means take the variable, a, add five to it or add whatever value is on the right hand side to the

original value.

Then when you get the result, assign it back to the variable.

A So when I rerun this file, you'll see the result is the exact same and that is to be expected because

line number three is a shortcut for line number two.

The way I like to reason about it is I like to look at these symbols and think about them in order from

left to right.

And that describes the order of operations.

So first up is the plus.

So I think to myself, first ADD and then the equal sign is the assignment.

So then assign.

So first ADD and with the result, assign that back to a and then what we add in this case, five is

what goes on the right hand side of the plus equals symbol, right?

So similarly, if I did plus equals seven, that would mean add seven and assign back to a so a starts

out as ten, then we add seven to get 17, then we reassign back to a so a when I output it with the

puts method is going to be equal to 17.

So that plus equals is an example of a shorthand, which just basically means a shortcut, a syntax

that allows us to accomplish the exact same result but with less code.

And this will actually apply to a lot of different mathematical operations in Ruby.

So for example, we can do the same thing with subtraction.

So let's say I have a variable here called B and I'll assign it to 100.

And let's say I want to subtract, let's say 40 from B and assign the result back to be the first way

to do this is to say B equals B -40.

So once again, Ruby will evaluate this first 100 -40 will give us 60, and then Ruby will reassign

B to the final evaluation of 60, and B will be equal to the value of 60.

There it is on the right hand side.

Another way to accomplish this operation is to say B, and then this time around, the symbol is going

to be minus equals.

And it works the exact same way.

It tells Ruby first, subtract the value on the right hand side from B's current value, and then once

you get that result, assign it back to B, So this means take 100, subtract 40, you're going to get

60, then reassign back to B, and that way we're going to get the exact same result 60 on the right

hand side.

So lines seven and eight are equivalent.

They accomplish the same technical result.

But because this kind of logic is very common, Ruby also has this helpful shortcut to help us accomplish

the exact same thing.

One more example with multiplication.

Let's say I have a variable called C equal to three, and let's say I want to multiply the value by

four and assign it back to C the first.

Option looks like this.

C equals C times four.

Ruby will evaluate this side first, so it's going to plug in three where C is, It's going to say three

times four gives us 12 reassign C to be 12.

So then C when output is going to be equal to the value 12 But we can simplify this syntax with a shorthand

that looks like C followed by a asterisk equals sign, and then the value we want to multiply by.

So once again, follow the logic from left to right.

First, the asterisk, which is the multiplication operator tells Ruby Multiply the current value of

C by the value on the right hand side, which is four.

Then once you get that product, once you get that final result, reassign it back to the C variable.

So this means take three, multiply by four to get 12 and reassign 12 back to C.

So when I execute the file, we're going to get the exact same result.

All right.

As it turns out, a lot of these symbols will actually work even in non-mathematical situations.

So we know that the plus symbol does addition when it comes to numbers, but it also does concatenation

when it comes to strings.

And as we'll find out, something like this can also work with strings.

So, for example, let's say I have a variable like name and name equals, let's say Boris.

If I want to say something like name plus equals the great, and I'm just going to add a space at the

very beginning, what this means is take the current value of the name variable, which is the string.

Boris concatenate with the plus sign the concatenation operator in this case concatenate or append this

string to the end of Boris.

And once you get that brand new string of Boris, the great reassign, the name variable to that new

string of Boris to great.

So this now is going to equal Boris to great.

And that's why I made sure to add a space right here at the beginning of the string just to make sure

we have a space after the end of Boris.

But you'll notice the symbols here work the exact same way as they do with addition.

It's just that we're working with strings.

So Ruby knows that we need to concatenate because we're dealing with text rather than add, because

here we're dealing with numbers.

But the same principle applies whenever you have this kind of operation where you have a value being

represented by a variable and you want to perform some logic on that value, maybe you want to add or

subtract or concatenate and then you want to take the result of that operation and reassign it back

to the original variable.

It's for those kinds of operations that these shortcuts exist and they just offer you a little bit less

syntax, a little bit less code to write to accomplish the exact same result.

All right.

That's all there is to cover in this lesson.

So I will see you in the next one.
```
a = 10
# a = a + 5
a += 7
puts a

b = 100
# b = b - 40
b -= 40
puts b

c = 3
# c = c * 4
c *= 4
puts c

name = "Boris"
name += " The Great"
puts name
```

## 39. Constants

In this lesson, we'll learn about constants in Ruby.

So a constant is similar to a variable in the sense that it assigns a name to a value in order to provide

context.

The difference, as the name suggests, is that a constant is a name assigned to a value that should

not change over the program's execution.

So the whole point of a variable is that its value can vary over the program's execution.

Something can change as the program runs over time.

A constant in comparison is simply a name assigned to an unchanging value.

And sometimes you want a name for a value, but that value isn't going to change.

So, for example, classic one.

Let's say you're writing a geometry program and it involves the mathematical symbol.

Pi Pi is 3.14159.

So we can declare pi like this pi equals 3.14159.

But then pi is a regular variable and it is subject to change.

In reality, a value like pi is not something that's going to change as your Ruby program runs, right?

It's not something that can change.

Like let's say we're keeping a track of a count of how many operations were done or how many times we've

talked to the user.

It's not something that has the potential to vary.

Pi is just a constant, unchanging value that needs to stay the same.

But we may want to provide context to another developer reading our code that 3.14159 should have a

simpler name like Pi Pi throughout the program rather than consistently having to reference that complicated

floating point number.

So what we do in Ruby is in order to create a constant, we use the exact same syntax as we do for a

variable, but we capitalize the first letter.

So as soon as I make this a capital P, this automatically becomes a constant, which means if we try

to change the value of Pi moving forward, Ruby is going to give us a warning.

It's not actually going to be an exception.

The program is still going to work, but Ruby will give us a warning.

Before we get there, though, I do want to clarify that from a technical perspective.

A capital first letter is all we need to make a name a constant rather than a variable.

But the popular community convention is that if you're going to use a constant, you should uppercase

all of its characters, and that just makes it easier to identify.

Once again, this is not a technical requirement from the language's perspective.

It's just a common community convention.

So rather than PI like this, what you'll typically see is pi like this pi.

All right.

As another example, let's say we're writing some kind of financial accounting program that deals with

tax rates and the tax rate is just a floating point number.

Maybe that's a value that is not going to change over the course of our program, but we still want

to give it a name to provide context to what it is.

So that code might look something like this.

I'm going to create a constant tax underscore rate notice.

Once again, I am beginning the first letter as a capital letter, and that is the important detail

from a language perspective.

But then I'm writing the entire constant in capital letters, and that is a community perspective.

And let's say my arbitrary tax rate for my program is 0.077%, rather than having to repeat 0.07 all

over my file, I now have a name representing that value.

Giving it context Tax rate is now something I can use throughout my program.

It's just the constant because it's not going to change over the course of the program's execution.

So right here you can see I can output my constants the exact same way that I can output my variables

because they're basically the same thing.

The only difference is the purpose they serve.

Constants are names for values that shouldn't change.

Now take a look at what happens if I actually try to change it.

So if I take tax rate and I assign it to something different like 0.13, as it turns out, the program

will still work.

Let me show you.

By outputting tax rate after the fact, I want to run this file and you'll notice right here we are

going to see 0.13 output.

So we did successfully change the value of that constant.

It sounds kind of silly because the name constant suggests that something shouldn't change.

But as we've talked about many times before, Ruby is a very open language.

It trusts you to do the right thing.

It's going to give you permission to do the wrong thing.

But it's also it's up to us to kind of enforce those best principles.

So you'll notice we're going to see a warning here, warning previous definition of tax rate was here.

Right.

Which means Ruby has identified, hey, you told me tax rates should be a constant.

You gave it a capital first letter, and then you're trying to change it later in the file.

That's not a good sign.

This should probably be a variable, right?

And so that's a warning sign.

So Ruby will allow this kind of.

Quote unquote bad code.

But it's not.

It's up to us to prevent ourselves from writing code like this.

So I'm going to comment it out.

And obviously, if a value has to change over the course of a program, that's totally fine too.

But for that you should just use a variable.

It depends on what your program needs to do and for the things that are going to stay constant, you

can use constants and for the things that are going to change over the course of the program's execution,

you can use a variable so variable for things that change constant for things that do not.

All right.

That's all there is to cover in this lesson.

And I will see you in the next one.

```
PI = 3.14159
TAX_RATE = 0.07

puts PI
puts TAX_RATE

# TAX_RATE = 0.13
# puts TAX_RATE
```
# sección 4: Object Methods

## 41. Intro to Object Methods

Welcome to the next section of the course.

This is going to be an exciting section because we're going to start to see the power of objects in

Ruby, and we're going to do that by interacting with various object methods.

So just to recap quickly, Ruby is an object oriented programming language.

That means a Ruby program consists of entities called objects.

An object is just a digital data structure.

It's a container for some kind of information that also provides ways to interact with that information.

Different objects, such as integers versus strings, excel at storing and manipulating different types

of data, different types of information.

Just like in the real world, right?

A number represents a different idea than a piece of text.

So in Ruby, an integer and a string are called different objects.

Okay, here is where we start to introduce new ideas to this object oriented paradigm.

So objects in Ruby have methods, and a method is just a behavior or functionality that the object is

capable of performing.

A method is a command to an object or a message to an object.

It's us asking the object to do something for us.

Now we've actually explored methods before.

In Ruby, for example, we've called puts a method.

The puts method simply outputs text to the screen like Hello World.

But puts is a different kind of method because it is a method that is available at the top level.

We can just write it regularly inline like so the methods that we're talking about in this lesson belong

to specific objects.

So, for example, what we have here is a string.

A string is an object in Ruby, and all string objects in Ruby are going to have specific methods on

them.

They're behaviors that we can ask that string to do for us.

So what we can do here is invoke the method or call the method.

We use the exact same terminology that we use with methods like puts, except we're calling these methods

specifically on an object rather than using them at the top level of our program.

The way that we invoke a method on an object is by writing a dot after that object and then writing

the method name.

So these method names are not up to us.

They are built by the Ruby team.

Now, the object that we invoke the method on, in this case, the string of Hello World is called the

receiver because it is the thing that is receiving our method, receiving our message.

So let me give you a very simple example.

Every string in Ruby is going to have a method called length.

So I'm just going to write dot length and that's it.

So we write the object, then a dot, then the method name.

What the length method will do is it's going to tell us the number of characters within that string.

In this case, we're going to get 11 because Hello has five, world has five, and then the space also

counts as a character.

So five plus five plus one equals 11.

So this is an example of us invoking the length method on a string.

The method is just a behavior or functionality, something that the string can do for us, something

that the object is capable of.

All right, So what we're getting on the right hand side, that 11 is what we call the return value

of the method.

The reason it's called a return value is it is what the method is returning to us.

It is the final output.

We're starting with an original string.

We're invoking the length method, and that length method is producing or returning a value of 11.

Now, an interesting way to think about it is this.

11 right here is its own object.

In Ruby, it's a number.

So we are starting with a string object.

We are invoking the length method on it and we're getting back another type of object, which is the

number or the integer in Ruby.

Let me give you another example of a method once again on a string.

So let's write Hello World right here.

And as I mentioned, all of the strings in Ruby are going to have these methods baked in.

These are functionalities that are going to exist on any kind of string that you declare in Ruby.

So, for example, another method we can invoke on a string is called Upcase.

And what Upcase will do is return a brand new string where all of the characters are going to be capitalized

in uppercase.

So what we're going to get here is a new string on the right with Hello World in all caps, right?

So this is an example of something that is baked into Ruby that developers do not have to build from

scratch because it is simply available on any string that we want.

A method is just a command.

And so in this case, we're saying, here's a string of Hello world, please Ruby, run this command

upcase on it.

And the uppercase command returns a new value to to you produces a new object for you, which is a new

string of hello world in all caps.

So uppercase gives you a new string in all caps.

There's also a complementary method called Downcase that gives you a new string in all lowercase letters.

So let me start with something totally different.

Let's do a string here in all caps.

Like totally different.

This is a totally different string from Hello World in the sense that it has different characters,

but it is still the same type of object.

It's still a piece of text.

It's just a piece of text storing different characters.

However, any string that we have in Ruby is going to have the same combination of methods, the same

family of behavior available on it.

So this string is also going to have a length method available on it.

It's also going to have an uppercase method available on it, and it's also going to have the new method

that I want to introduce, which is Downcase.

Once again, the syntax is the same.

We write a period after the object, then the method we want to invoke, and that method has to be spelled

the exact same way that the Ruby team defined it.

So we can't just simply do downcase with a capital E or with an underscore in between.

These are predefined functionalities, so we have to reference them exactly as they are called.

So Downcase is going to produce a return value of a new string where all the characters from the original

string are in lowercase.

So it looks like this.

So once again, these values right here are the return values of these methods.

We are invoking or calling these methods and they are producing a return value and that is what we're

actually outputting with the puts method.

So puts is waiting until this thing evaluates to produce the return value and that's what we're actually

outputting to the screen.

It's important to note that we can call methods on strings or a name that is referencing a string or

any object.

So for example, we can call methods on variables.

It's not that the method is being called explicitly on the variable because the variable is a name.

What we're doing is calling a method on the object that that variable is referencing.

So for example, if I do something like expression here as my variable name and I assign that to totally

different and then I output puts expression dot downcase.

Once again, I am calling the Downcase method on this string right here, and then I'm going to get

the exact same result of totally different.

So a variable is just a name, and whenever Ruby sees it, it substitutes it for its original value.

So all we're doing here when we call Downcase is calling the method on this string.

And Downcase is an example of a method that is available specifically on a string.

So objects are going to have exclusive methods and shared methods depending on their object type.

So there are things that only a string can do.

So a string is going to have some exclusive methods of its own.

And similarly, there are things that only a number can do, and they're going to be exclusive to a

number object in Ruby.

And there's things that both strings and objects and both strings and numbers can do, and those methods

are going to be shared.

So it is somewhat of a memorization exercise in remembering what object I'm working with and what its

capabilities are, which is going to be reflected in the methods that it has.

But the idea remains the same no matter what kind of object you're working with in Ruby, methods are

just behaviors or functionalities that that object is capable of performing.

One final thing I want to show you to close this lesson off is in Ruby, whenever you invoke a method,

you can optionally provide parentheses at the very end of that method name.

So no spaces, just parentheses like so.

And this is a very common syntax in other programming languages.

When you are invoking a method, you provide the opening parentheses and then the closing parentheses.

And sometimes you can even provide values inside those parentheses and we'll talk about that in later

lessons.

But it's the exact same syntax.

At the end of the day, it is just running or invoking that method.

So while parentheses are going to give you the same result and I can show you that by rerunning the

file, the best practice in the Ruby community is to exclude or remove parentheses if they are not needed.

So because these methods just work by themselves without the need for parentheses, if it is the simpler,

more elegant syntax, Ruby is usually going to prefer it.

So this is how you'll typically see it written within other people's code.

All right.

And that's all there is to cover in this lesson.

An object is just a digital data structure.

It's a type of data.

A method is a functionality that that object is capable of.

A method is a message that we send to that object that asks it to do something for us, produce something

for us.

And we invoke methods by writing a dot after the object or a variable that is referenced.

Saying that object.

And then we write that method name.

That method name is not up to us.

These methods have been defined by the Ruby development team.

They are baked into the Ruby language, so we have to know what they are and then what they do for us

because they're going to do things so that we developers don't have to write this logic from scratch.

If you have a string in Ruby and you need it in all uppercase, that functionality is already available

to you via the uppercase method.

And the same thing applies if you need to take the length of a string to find out how many characters

it has, that behavior is available to you via the length method.

So you just write a dot and then the name of the method and that will produce a return value, which

is typically going to be another object.

It can be an object of the same type.

In this case, Hello, World Uppercase produces a string as well, or it can be an object of a totally

different type.

For example, the length method is called on a string of Hello World but produces an integer at the

end of the day.

So a method may produce an object of the same type or of a different type, but the core reason remains

the same.

The reason for a method is to issue a command to an object, an existing object behavior available on

that object that will produce a new value for your program to utilize.

All right.

That's all there is to cover in this lesson.

So I will see you in the next one.

```
puts "hello world".length
puts "hello world".upcase
puts "TOTALLY DIFFERENT".downcase

expression = "TOTALLY DIFFERENT"
puts expression.downcase

```

## 42-Integer_Methods.rb
In this lesson, I want to show you some methods that are available on integer objects in Ruby just

to showcase that the way that we invoke a method is going to be consistent regardless of the type of

object that we are working with.

So for example, here is the integer ten, and that is not a string.

That is a totally different type of object.

It is an integer, but methods work the exact same way as they do on strings, because everything in

Ruby is an object and objects are going to have different methods.

So, for example, if I want to invoke a method on this integer, it's as simple as putting a dot and

then putting a valid method name.

So for example, there is a method called next and that is going to give us a number one higher than

the number that the method is invoked upon.

So the next value after ten and that is going to give us 11.

So the return value of the next method is a new integer object storing the value.

11.

Here's another example.

If I take negative one and call next on that, we're going to get the value zero.

Same exact principle.

We're starting with an object.

We're using the dot syntax to invoke a method that basically means running a procedure or asking the

object to do something for us.

And that operation will typically produce a return value like the ones we see on the right hand side.

And that's going to be another object of its own.

That's why everything is object oriented, because we're starting with an object, a data structure,

we're interacting with it, and we're producing a new object, a new data structure.

So that is next.

And there's actually going to be a method that does the exact same thing, and that is called successor,

which is abbreviated as CC.

That is short for successor.

It's just an alias, which means an alternate name for the same method.

So this will do the exact same thing.

It's going to give us the next value in sequence.

Now if you want to get the number one before there is a similar method called predecessor, Pred is

its shortened name and that will give you a number one lower.

So here we can see nine.

Right here is the predecessor of ten.

And if I take, for example, negative one and call the predecessor method on that, we're going to

get negative two.

So this is basically the exact same thing as either adding plus one or subtracting minus one.

And those are both valid ways that we can arrive at the same result.

But this is thinking about that exact same problem from a method oriented approach, just to get us

thinking about what exactly a method is.

It's just the command.

It's an instruction to a given object to do something or to produce something.

And methods work the exact same way on integers as they do on strings and as they do on every other

type of object that we're going to be exploring throughout the course.

So hopefully that gives you a better sense of exactly what an object method is.

And I will see you in the next lesson.

```
puts 10.next
puts -1.next
puts 10.succ

puts 10.pred
puts -1.pred

```
### Coding Exercise Solution: Intro to Object Methods

```
actor = "Stallone"
 
# Use a method to determine the number of characters in 
# the string above. Output the value to the screen.
puts actor.length
 
# Using the string above, invoke a method to create a new string 
# with all characters in UPPERCASE. Output the value to the screen.
puts actor.upcase

```

## 44. Exceptions: NoMethodError

In this lesson, we'll introduce another exception in Ruby, another error that can occur in our program.

And it is the no method error.

The no method error exception occurs when we reference a method that does not exist on an object.

So the first way that we can trigger this error is simply by making a typo.

So for example, if I have a string right here like Hello and I call the length method on it, that

method of course exists.

So we're going to get the return value of five.

However, if I accidentally misspell the method like so that is not a valid method on a string object.

So we're going to get an error when we run the file and it's going to tell us undefined method length

for hello, which is our specific string.

And then here it's going to tell us what the actual object type is, which is string.

So you're going to see once again the place in your code where the error occurs.

And then this helpful message from Ruby, Hey, did you mean this method, which is length?

And that is correct.

And that is how you can identify mistakes in your code.

The second way that you can make this mistake is if you simply reference a method that does not exist

at all.

So, for example, the idea of a length exists on a string.

It is the number of characters on that string object.

In comparison, an integer like five really doesn't have any concept of length.

It's just a number.

It's a value.

So if I make a mistake and think that there is a length method on an integer object, there is none.

So I'm going to get the exact same exception where Ruby will say you have an undefined method length

on a value of five, which is an integer object, which is a no method error exception.

The name kind of describes the situation.

It is an error because there is no such method.

No method of that name exists.

In this case, Ruby cannot even offer you a suggestion because it is not a typo.

It is just the fact that a method called length does not exist on a ruby integer object.

It only exists on a string object.

And that's really all there is to cover in this lesson.

As always, I want to make sure you see these errors so that you become comfortable with identifying

them and also not worrying whenever you run into them in your code.

That's all there is to cover here and I will see you in the next lesson.

```
# puts "hello".lenth

# puts 5.length
```
## 45. Method Chaining
In this lesson, we'll learn about method chaining.

What it means to chain methods is to apply a sequence of methods in order, usually on the same line.

We're creating a chain or a sequence of methods right after each other.

And the reason we're going to be able to do this is because we're always working with objects in Ruby,

and objects are going to have methods, including the objects that are the return values of other methods.

So let me show you what I mean.

Let's begin by declaring a string.

It's just going to be an arbitrary string of Hi there, and I'm going to invoke the Upcase method on

that string and output that result.

And that of course is going to be a string with the characters.

Hi there.

In all uppercase.

Now here's an important thing to consider What the Upcase method returns to us as a return value is

a brand new string object, right?

It's the exact same type of object as we began with right here because we are getting a string object

back and because every string object in Ruby has methods, we can continue to invoke methods on this

resulting string object right here.

So let's say I wanted to take this string, this uppercase string and find out its length in order to

find out the length of a string, I simply invoke the dot length method.

Right?

just.to invoke a method and then the method name.

And we have a valid string right here.

It is being dynamically generated from the Upcase method, but it is still a string nonetheless, and

thus it is going to have a length method.

So right here I can simply do dot length.

And when I output this, we're going to get eight.

All right.

So what is going on here?

So here's the entire process in sequence.

We begin with a string of hi there.

In all lowercase, we invoke the uppercase method on that string to get a brand new string of Hi there

in uppercase.

That new string is a string object, so it's going to have the exact same string methods like uppercase,

like downcase and like length.

And then on that uppercase string, we invoke the length method on that string object and that tells

us the final value of eight.

And what is eight here?

Eight is also an object in Ruby.

It is a integer object and we can actually continue to sequence on a whole bunch of methods in here.

So for example, we know in Ruby that we have the successor method on an integer which returns the next

number in line.

So knowing that this evaluates to an integer and knowing that an integer object has a successor method,

we can do dot oops right here.

Dot successor dot Sukaesih.

So we're going from string to string to integer, and then the successor method returns a new integer

object equal to nine, and that integer object is going to have its own methods as well, right?

So the entire process here in a single line here is just taking respective objects and knowing the methods

that they have available and just simply invoking them on the successive object that we get.

And that is why it is called method chaining, because we are chaining on creating a chain, creating

a sequence of methods in order, and they can consist of different objects in between.

Right?

There's another very, very simple and silly example.

If I start with something like a integer, like ten, we know that that object of an integer has a next

method that's going to give us the value.

11 But not just the value 11 in human terms, but in Ruby terms, it's going to give us a new integer

object equal to 11.

And that integer object is also going to have a next method.

So if I sequence on next on that resulting return value, this value of 11, we're going to get 12,

right?

And then if I take this integer that I get from this entire operation, that integer is also going to

have predecessor and next and successor methods.

So for example, right here I can do pred for predecessor, which means start with ten call next to

get a new integer object equal to 11 call next on that integer to get a new integer object equal to

12 and then call predecessor on that 12 integer object to get a new integer object which when printed,

will equal 11.

And that's just kind of a fun exercise to remind us in Ruby that we're always dealing with objects in

one way or another.

We can begin by declaring our own objects in line like we did with the value Hi there, or ten.

But even when we invoke a method using our dot syntax, we are ultimately getting not just a return

value but another Ruby object.

And that Ruby object is going to have the same functionalities and behaviors available on them right

there, all of the same type.

Every string is going to have this combination of methods.

Every integer is going to have this family of methods.

And so we're getting back brand new objects, but they all have the same interface, they all have the

same functionality to perform these operations and behaviors through methods.

And with method chaining, we're just creating a chain of these of these methods in sequence to arrive

at some kind of result.

Always an object at the end of the day.

All right.

That's all there is to cover in this lesson.

So I will see you in the next one.


```
puts "hi there".upcase.length.succ

puts 10.next.next.pred
```
## 46. The inspect Method

In this lesson, I want to introduce a method that is available on every Ruby object, and it is the

inspect method.

The inspect method converts an object to a string representation that is fit for debugging.

So you may recall earlier in the course that we introduced the P method, it was just one letter, it

looked like this.

And what the P method offered us is a more technical output that is beneficial for a developer to be

able to see more details about an object.

So, for example, I showed you that we can do something like Hello World here and use my slash an escape

character to print out a string that included the double quotes as well as the presence of that slash

n character for a new line.

In comparison, if I did this exact same string, but I used the puts method that would be a much more

human readable representation where there were no quotes around the string.

So what I want to show you is that what the P method does is it actually calls the inspect method on

whatever value we provide to actually output.

So what we have right now on line number four is equivalent to taking line number one and calling the

inspect method on that string or any other Ruby object for that matter.

So when we invoke the inspect method, it takes the object that we have invoked the method on and it

converts that object to a string representation that is helpful for debugging.

So a more technical representation that tries to communicate more technical details about that given

object.

Right now we're only seeing this example with the context of strings just because we don't know that

many ruby objects.

But you'll come to discover as we progress throughout the course, that inspect will always give you

kind of a better look at that object and more of its details.

And on a string, it's no different.

The point here, though, is that the inspect method right here is the exact same thing as what happens

when we invoke the P method in Ruby.

So what P actually does behind the scenes is it takes the object we give it and secretly calls, inspect

on it and then outputs that result to the screen.

So it is actually the inspect method behind the scenes that converts the given object into its technical

representation.

And this is just one example of how Ruby's own methods like P interact with specific object methods

like inspect behind the scenes.

This is basically just an operation for this behind the scenes.

This is kind of the nice way of writing this code out fully.

Whenever we use P, it's basically a shortcut to tell Ruby, Take the object, call the inspect method

on it and show me that output in the output of the program.

All right.

That may be a little bit too technical and may not be super beneficial right now, but hopefully it

starts to shed light on the fact that a lot of these operations and methods and objects in Ruby are

all interrelated.

They all connect to each other and a lot of these operations just represent method calls on objects.

At the end of the day, that's all that methods are.

They're just behaviors available on these data structures that we are interacting with throughout our

program.

That's all there is to cover in this lesson.

So I will see you in the next one.

````

```
















































































