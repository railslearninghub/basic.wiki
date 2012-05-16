*Note*: These instructions are based on http://ryanbigg.com/2010/12/ubuntu-ruby-rvm-rails-and-you/ which are more up-to-date for Ruby 1.9.3 and Rails 3.2


# Setting up the Rails development environment on Ubuntu

# 1. Install Ruby dependencies 

Install all the packages that are required to compile Ruby. Also install Git and Sqlite3 packages.

These are system wide, so they only need to be done once for each machine.

    sudo apt-get update
    sudo apt-get install build-essential openssl libreadline6 libreadline6-dev curl git-core zlib1g zlib1g-dev libssl-dev libyaml-dev libsqlite3-0 libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev ncurses-dev automake libtool bison libpq-dev

# 2. Install RVM

RVM is the [Ruby Version Manager](https://rvm.beginrescueend.com/). It can be used to install and manage multiple versions of Ruby. We will use RVM to install Ruby 1.9.2, but first let's install RVM itself:

RVM is installed in the user's home directory.

    bash -s stable < <(curl -s https://raw.github.com/wayneeseguin/rvm/master/binscripts/rvm-installer)
    source ~/.bashrc

After running these, the `rvm` command should be available in your shell.

# 3. Install Ruby using RVM

    rvm install 1.9.2
    rvm use --default 1.9.2
 
After this, you should have a `ruby` command available whenever you open a shell. You can test this by running `ruby -v` which should print out the ruby version 1.9.2

# 4. Install required Gems

    gem install bundler
    gem install rails

# 5. Install Rails extensions for GEdit

If you'd like to use [GEdit](http://projects.gnome.org/gedit/) for editing Ruby/Rails code, [the GEdit Rails extensions](http://runningwithrails.com/2011/02/configuring-gedit-for-rails/) will be very helpful:

    sudo add-apt-repository ppa:ubuntu-on-rails/ppa
    sudo apt-get update
    sudo apt-get install gedit-gmate
    sudo apt-get install gedit-plugins