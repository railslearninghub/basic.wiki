# Eficode Academy - Ruby on Rails - Basic

[[http://eficode.com/images/logo.png]] 

**Welcome to Ruby on Rails Basic course provided by Eficode Academy!**



***



## About the course

The aim of this course is to teach Ruby on Rails Basics that would serve as a foundation for an Intermediate course offered later. After completion of this course, you will learn how to create a database driven Web application with basic functionalities available on the Internet. The entire application developed throughout this course is hosted at Github driven by Git version control system.

There will be one team assignment introduced in the middle of the course. In this assignment students will have to come up with one feature for the Web application developed throughout the course. In the last session there is a demo, where students will explain what they did and how it works.


## Running courses

  * [[Haaga Helia - Spring 2012]]

## Course Chat

We also have a chatroom in [[Campfire|https://eficodeacademy.campfirenow.com/]] for the course. All the participants should have received a personal email invitation. If you haven't got an account and want one, contact your teacher.


## What if I missed the session or some code?

If you missed a session or simply want to get the latest code base go to [[Git Tags|https://github.com/Eficode/rails-basic/tags]] of this project. Then click on the session ZIP you want to download. **Note**: Do not try get the future sessions as you will have problems following along in the class.

After you extracted the sources, change to project directory and execute these commands:

    # Install missing package dependencies (Gems)
    bundle install

    # Run latest Database migrations
    rake db:migrate




Furthermore, every commit we do in teachers' repository is described in details. For instance, if you want to see instructions for *session 1* steps in Github, open [[Commits view|https://github.com/Eficode/rails-basic/commits/]] and switch to *session-1* tag as shown below. Then click the *plus* icons to expand the commit message instructions.

[[/images/github_branches.png]]

***


## Contents

### Session 1: Hello, Rails!

In this session students will learn how to setup Ruby on Rails 3.1 application and related components required to further progress with the course. We will introduce students to Rails architecture, as well as the guiding principles and methodologies. Rails MVC (Model View Controller) architecture and the general flow of Rails framework internals are discussed. Moreover, students will learn basics of Git version control system, Github and deploy a Library application to Heroku. We will examine how to use Rails CLI (Command Line Client) Generator to create our first controller.

* [[Slides|/sessions/1/Eficode_Academy_Rails_Basic_Session_1.pdf]]
* [[Cheatsheet|/sessions/1/session_1_cheatsheet.pdf]]
* [[Exercise 1 - Git|/sessions/1/git_exercise.pdf]]
* [[Exercise 2 - Modify Push|/sessions/1/modify_push_exercise.pdf]]

Additional references:

* [[Getting Rails setup on Ubuntu workstation|Setting-up-the-Rails-development-environment-on-Ubuntu]]
* [[Getting Rails setup on Windows|http://railsinstaller.org/]]

### Session 2: Introduction to Ruby

In this session students will learn basics of Ruby necessary to understand the Rails framework. We will learn Ruby syntax, OOP (Object Oriented Programming) design in Ruby, data types, Blocks and Iterators, Control structures, Exceptions and other topics. Students familiar with languages such as Java, JavaScript, PHP, Perl or Python, will find this beautiful language pretty easy to pick up.

* [[Slides|/sessions/2/Eficode_Academy_Rails_Basic_Session_2.pdf]]
* [[Cheatsheet|/sessions/2/ruby_basics_cheatsheet.pdf]]
* [[Exercise 1 - Strings and Methods|/sessions/2/exercise_1_strings_and_methods.pdf]]
* [[Exercise 2 - Control Structures|/sessions/2/exercise_2_control_structures.pdf]]
* [[Exercise 3 - Blocks and More|/sessions/2/exercise_3_blocks_and_more.pdf]]

Additional references

* [[Ruby 1.9 API|http://rubydoc.info/stdlib/core/1.9.2/frames]]
* [[Why's Poignant Guide to Ruby|http://tiny.cc/poignantguide]]
* [[Ruby Koans|http://rubykoans.com]]
* [[Learn Regex The Hard Way|http://regex.learncodethehardway.org/book/]] - for learning regular expressions (not covered in depth during the course but very, very useful!)

### Session 3: ActiveRecord, Validations and Unit testing

In this session we will start planning a Web application developed throughout this course. Students will create their first Model and learn how to write migrations to reflect Model changes in the SQLite database. Creation of application business logic will be TDD (Test Driven Development), where students first create Unit tests and then write an implementation. In addition, we will learn how to validate Model data and create negative tests.

* [[Slides|/sessions/3/Eficode_Academy_Rails_Basic_Session_3.pdf]]
* [[Cheatsheet|/sessions/3/crud_validations_cheatsheet.pdf]]
* [[Exercise 1 - Unit testing the ISBN validator|/sessions/3/exercise_1_unit_testing_the_isbn_validator.pdf]]
* [[Exercise 2 - Validations and unit testing|/sessions/3/exercise_2_validations_and_unit_tests.pdf]]
* [[Exercise 3 - Finalizing ISBN validation|/sessions/3/exercise_3_finalizing_isbn_validation.pdf]]

Additional references

* [[Testing in Rails|http://guides.rubyonrails.org/testing.html]]
* [[Ruby 1.9 Test::Unit assertions|http://www.ruby-doc.org/stdlib-1.9.3/libdoc/test/unit/rdoc/Test/Unit/Assertions.html]]
* [[Rails Migrations|http://guides.rubyonrails.org/migrations.html#using-models-in-your-migrations]]
* [[Migrations cheatsheet including database type mappings|http://cheat.errtheblog.com/s/migrations/]]
* [[Active Record Querying|http://guides.rubyonrails.org/active_record_querying.html]]
* [[Rails validations and callbacks|http://guides.rubyonrails.org/active_record_validations_callbacks.html]]
* [[Rails for Zombies|http://railsforzombies.org]]

### Session 4: REST and CRUD

In this session we will extend our Web application with RESTful (Representational State Transfer) controller and learn how to interface with the Model created in the previous session. Further on, CRUD (Create, Read, Update, Delete) concept will be studied together with core HTTP methods used in Rails application development: GET, POST, PUT, DELETE. The implementation developed in this session will be supported by Rails functional tests. We will end the session with adding HTML forms, JavaScript/CSS assets, form validations, as well as learn how to use Rails partials.

* [[Slides|/sessions/4/Eficode_Academy_Rails_Basic_Session_4.pdf]]
* [[Cheatsheet|/sessions/4/rest_crud_cheatsheet.pdf]]
* [[Exercise 1 - Show a Book|/sessions/4/rest_crud_ex_1.pdf]]
* [[Exercise 2 - Book Edit and Update|/sessions/4/rest_crud_ex_2.pdf]]

Additional references

* [[Resource Routing|http://guides.rubyonrails.org/routing.html#resource-routing-the-rails-default]]
* [[Rendering Partials|http://guides.rubyonrails.org/layouts_and_rendering.html#using-partials]]
* [[Functional Tests|http://guides.rubyonrails.org/testing.html#functional-tests-for-your-controllers]]
* [[How I Explained REST to My Wife|http://tomayko.com/writings/rest-to-my-wife]]
* [[CRUD is not REST!|http://nicksda.apotomo.de/2010/10/rails-misapprehensions-crud-is-not-rest]]

### Session 5: Associations. Active Record Query Interface

In this session we will add more Models to our Web application and learn how Rails associations work and map to the relational database. We will generate a Rails scaffold to speed up implementation and show the relation to CRUD studied in the previous session. We'll also see how model relationships can be expressed in the controller layer using nested resources.

We will extend our Web application with Searching functionality by utilizing Rails Active Record Query Interface. Students will learn how to query objects, order results, scopes, joining tables and more.

* [[Slides|/sessions/5/Eficode_Academy_Rails_Basic_Session_5.pdf]]
* [[Exercise 1 - Reservation model|/sessions/5/exercise_1.pdf]]
* [[Exercise 2 - Reservation create|/sessions/5/exercise_2.pdf]]
* [[Homework - Implementing Books searching|/sessions/5/homework.pdf]]

Additional references

* [[Rails Validations and Callbacks|http://guides.rubyonrails.org/active_record_validations_callbacks.html]]
* [[Resource Routing|http://guides.rubyonrails.org/routing.html#resource-routing-the-rails-default]]
* [[Rendering Partials|http://guides.rubyonrails.org/layouts_and_rendering.html#using-partials]]
* [[Functional Tests|http://guides.rubyonrails.org/testing.html#functional-tests-for-your-controllers]]
* [[ActiveRecord Querying|http://guides.rubyonrails.org/active_record_querying.html]]
* [[Foreign key constraints on Database level with foreigner gem|https://github.com/matthuhiggins/foreigner]]


### Session 6: Asset Pipeline and jQuery

In this session we will learn what is Asset Pipeline and best practices organizing JavaScript and CSS assets in Rails application. We will also dive into jQuery basics to add frontend behaviours to our application. Moreover, we will learn about Rails responders that are very useful for building APIs and exporting data in formats such as XML, JSON, etc.

* [[Slides|/sessions/6/Eficode_Academy_Rails_Basic_Session_6.pdf]]
* [[Cheatsheet|/sessions/6/responders_assets_ajax_cheatsheet.pdf]]
* [[Exercise 1 - Bootstrapping The Layout|/sessions/6/bootstrap_exercise.pdf]]
* [[Exercise 2 - Ajax for Reservation|/sessions/6/ajax_exercise.pdf]]

Additional references

* [[Rendering in Rails|http://tinyurl.com/rails-rendering]]
* [[Rails Asset Pipeline|http://guides.rubyonrails.org/asset_pipeline.html]]
* [[Twitter Bootstrap|http://twitter.github.com/bootstrap/]]
* [[twitter-bootstrap-rails gem|https://github.com/seyhunak/twitter-bootstrap-rails]]
* [[jQuery|http://jquery.com/]]
* [[Searchable jQuery Documentation|http://jqapi.com/]]
* [[RailsCasts: Unobtrusive JavaScript|http://railscasts.com/episodes/205-unobtrusive-javascript]]
* [[RailsCasts: Twitter Bootstrap Basics|http://railscasts.com/episodes/328-twitter-bootstrap-basics]]

### Session 7: Team Assignment Workshop

In this session everyone can work on their team assignment ideas and implementations. Tair & Tero will help out with problems and give implementation tips. Note that this is only one session before the demos so we should already be finalizing the features in this session. 

* [[Deploying The Team Assignment to Heroku|https://github.com/Eficode/rails-basic/wiki/Deploying-The-Team-Assignment-to-Heroku]]

### Session 8: Demos

We will end the Ruby on Rails Application Development course by having team assignment demos. Every team will present what has been extended and how. We will then discuss and evaluate every teams’ work by providing improvement suggestions and corrections. The team behind the best feature selected by voting will get a prize from Eficode.