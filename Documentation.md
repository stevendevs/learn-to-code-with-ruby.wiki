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

```

