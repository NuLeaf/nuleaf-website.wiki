Just as a refresher on what it is, *back*-end web development involves working on the things that happen *behind* the scenes of the website. You'll be working on things the website's users can't see, like how the website works on the server, working with data from a database, and figuring out how the website processes data from the database.

All of those involve the back-end of web development. Here are some of the languages and technologies that the NuLEAF Website uses that you'll also be using in back-end web development:
- Main Technologies:
  - [PHP](https://secure.php.net/), a language made for web development
  - [MySQL](https://www.mysql.com/), a popular open-source database
- Extensions of the above:
  - [Composer](https://getcomposer.org/), a PHP package/dependency manager
  - [Laravel](http://laravel.com/), a popular PHP framework

The rest of this wiki page will explain in a little more detail what and why we use these technologies. If you want to learn all of these, you can check the **Resources** section of this wiki for optional places to learn from.

## PHP and MySQL
The main language you'll be working with in the back end is PHP. While there are plenty of other programming languages you may have heard of like C++ and Java, these languages aren't the best choices for web development. PHP, on the other hand, was, again, made for web development. It's also an easy language to pick up, which is one of the reasons why we decided to use it. This will hopefully ease your learning curve as there are a lot of other technologies you need to learn. Do not feel overwhelmed, however! All web developers have to start somewhere and all web developers have to go through similar learning curves.

MySQL stands for "My Structured Query Language". MySQL is a database, but it also provides a language that you need to learn. You won't be working with it directly for the most part, but you still need to understand how the language works, especially for fetching data from the database. There are other databases out there like Oracle SQL, PostgreSQL, and MongoDB. We chose MySQL because it's arguably the simplest to work with.

## Composer and Laravel
For the most part, you will not have to worry about using Composer. Composer is simply a tool that PHP developers use to manage other PHP tools. Your team leader will usually take care of working with it and isn't something that needs to be checked frequently by multiple people.

Laravel, on the other hand, you will get to know fondly. Laravel is a PHP web development "framework". Frameworks help to organize your code by giving it a very specific structure and frameworks can also help make web development easier for you by doing a lot of the tedious tasks for you. Once you get used to Laravel, you will (hopefully) start to see the difference in the amount of work that goes in when using a framework and when not using a framework.

We chose Laravel for the NuLEAF website this time not because it's light or simple; Laravel is a little more sophisticated than other PHP frameworks we could have chosen. However, one of the things Laravel has that the other PHP frameworks don't is its popularity. Since it's so popular, there's plenty of support for learning how to use it, help with troubleshooting, awesome documentation, and a large community behind it in general. One other factor that helped us decide was that, because of its popularity and awesomeness, you become more impressive as a CS intern to be able to tell your employers that you know how to use Laravel.