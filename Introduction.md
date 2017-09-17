This document is intended as a crash course for someone currently learning the process of software development. HvZ Core uses this document internally to onboard a new webmaster each year. To get started developing for `cwru-hvz-source`, visit our [setup page](Setup).

## Summary
CWRU HvZ Source is a web application build using [Ruby on Rails](http://rubyonrails.org/) ("Rails" for short). It uses [Postgres](https://www.postgresql.org/) (an SQL database) to persist data and [HAML](http://haml.info/) to present data to users via the web UI.

## Structure of a Web App
Web applications are typically structured using the **Model-View-Controller** (**MVC**) pattern. As the name suggests, such an application is mainly comprised of three types of objects: Models, Views, and Controllers.

* A **Model** contains data and business logic for an application. In CHS, we use models to describe real-world objects like players and squads, as well as intangible concepts like points and check-ins. The data stored in models is typically persisted in a database.
* A **View** displays data from a model to the user. Many views could utilize the same model to display its content in different ways. For example, a player in HvZ could be described in a paragraph, or simply have their attributes listed in table. Similarly, data in a spreadsheet might be represented as a table, or as a graph. The data is the same; the view is different.
* A **Controller** accepts input from the user and takes an appropriate action based on the input. For example, it might render a view that the user requests, or instruct a model to update its data. 

Dividing an app into these three types of components helps enforce **Separation of Concerns**: The division of a program into separate components, each of which has a distinct responsibility. For example, Models should not contain any information about how they are displayed; that is the job of a view. Views should define how the app responds to user input; that is the job of a controller. 

## Ruby
[Ruby](https://www.ruby-lang.org/en/) is a scripting language created in 1995 and popularized through the Ruby on Rails framework. It is object-oriented and very flexible. For more information about Ruby and its philosophy, visit the Ruby site's [about page](https://www.ruby-lang.org/en/about/).

Many resources exist for learning Ruby, including the following:

* [Zed Shaw's "Learn Ruby the Hard Way"](https://learnrubythehardway.org/book/). I (James, HvZ Core Webmaster 2016-2017) used this to learn Ruby before taking *EECS 293: Software Craftsmanship* in Ruby during Fall 2016. It teaches the basics well, but Shaw focuses on teaching general programming concepts, not "idiomatic Ruby" (see below). If you use this site to learn, I recommend also using another source to learn good Ruby idioms.
* [Ruby Koans](http://rubykoans.com/), a popular community choice

You can find more information on the [Ruby site](https://www.ruby-lang.org/en/documentation/). 

### Idiomatic Ruby (Programming "In" vs. "Into")
Ruby has a reputation of being very **expressive**: You can "say" a lot in very few lines. Because of this,  Ruby code is widely considered very readable.

Ruby **idioms** are concise, often-used patterns of Ruby code that accomplish tasks. Some idioms are intuitive and their purpose is immediately obvious; others may take some time to get used to. 

Taking the time to learn idiomatic Ruby is important for many reasons. In addition to making it easier for other Ruby developers to read your code, writing idiomatic Ruby is considered best because it will help you write "in" Ruby, not "into" it. 

This concept is best described in Chapter 4 of *Code Complete* by Steve McConnell (highly recommended!), but can be summarized as follows: Programmers program **in** a language when they utilize language-specific conventions and features. Conversely, they program **into** a language by using concepts from other languages in the language at hand. 

For example, in Java, it's conventional to declare a `for` loop that iterates through an array as follows:

```java
for (int i = 0; i < myArray.length; i++) {
  myArray[i].doSomething();
}
```

If you felt so inclined, you could write a similar a loop in Ruby:

```ruby
for i in (0..my_array.len)
  my_array[i].do_something
end
```

However, this is not considered idiomatic. More typically, loops in Ruby are written as follows:

```ruby
my_array.each do |item|
  item.do_something
end
```

or

```ruby
my_array.each { |item| item.do_something }
```

In other words, for each element in `my_array`, do something. The element is passed in as `item`. 

For an informal list of common Ruby idioms, check out [this StackOverflow question](http://stackoverflow.com/questions/613985/common-ruby-idioms) and its answers. The best way to learn Ruby idioms is to read and write a lot of Ruby.

## Ruby on Rails
CWRU HvZ Source is written using Ruby on Rails, a popular MVC framework written in the Ruby language.

Models are managed using **ActiveRecord**, an **Object-Relational Mapper** (**ORM**). An ORM is used to map relations in a database to objects in a programming language. Since Rails uses ActiveRecord, the developer typically does not need to write SQL by hand. 

In addition to models, views, and controllers, Rails includes a **router**, which maps URLs to views. In other words, when CWRU HvZ Source receives an HTTP request for a certain URL, the router decides which view is rendered and sent as an HTTP response.

### Model-View-Controller
## Version Control
In order to keep track of a software project's history, most projects are tracked using some form of **version control**. CWRU HvZ Source uses a popular system called **Git** for this purpose. The git **repository**, which contains everything needed to develop the project, is hosted on Github. 

Git is widely known to have a high learning curve. Fortunately, many tutorial exist that explain how it is used. I used [this one](http://learngitbranching.js.org) and found it very helpful. For in-depth explanations of all of Git's commands, check out the [official documentation](https://git-scm.com/doc). 

## Build and Dependencies
Rails applications use the 