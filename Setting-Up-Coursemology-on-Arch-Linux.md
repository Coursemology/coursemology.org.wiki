# Setting Up Coursemology on Arch Linux The Hipster Way

> Ground Control to Major Tom
>
> Commencing countdown,
> engines on
>
> Check ignition
>
> and may God's love be with you

*Warning: These instructions are entirely non-conformist, non-mainstream and counter-cultural.*

At the highest level, to get Coursemology up and running on your machine, you'll need:

* Ruby 1.9.3
* [Bundler](http://bundler.io/)
* MySQL
* A [Facebook](https://developers.facebook.com/apps) App's App ID and App Secret

## Ruby Installation

To install ruby, we shall use [RVM](http://rvm.io/). RVM stands for Ruby Version Manager, it helps you manage different ruby installations without setting your hair on fire. RVM's installation on Arch is pretty much the same for any other platforms. (You might want to inspect the script before executing with bash.)

    curl -L get.rvm.io | bash -s stable

Once done, add this to your `.zprofile` or `.zshrc`. Why `zsh` and not `bash` you say? Well, course we're hipsters. Hipsters use `zsh`.

    [[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"

Next, reopen your terminal and install ruby 1.9.3. Meanwhile, you may grab a cup of *real* [coffee](http://www.howtobrewcoffee.com/chemex.htm), it's going to take a couple of minutes.

    rvm install 1.9.3

## MySQL Installation

On Arch, MySQL is replaced by [MariaDB](https://mariadb.org/). Using it for Coursemology developement wouldn't be much of an issue as it is a drop in replacement for MySQL.

    sudo pacman -S mariadb

Start the `mysqld` service. (To start the `mysqld` service on bootup, simply run `systemctl` with `enable` instead of `start`) 

    sudo systemctl start mysqld

The database should now be running in the background. Lastly, configure the database with the provided script and restart the service. In the interactive script, you will get to set a password for the root user. Use the same password for the database connector in rails later on.

    mysql_secure_installation
    sudo systemctl restart mysqld

## Facebook App

Head over to the Facebook developers [page](https://developers.facebook.com/apps) and create a Facebook App. Any name will do.

![Facebook Apps](http://i.imgur.com/xFlP6ak.png)

Once created, a page like this will be presented to you, you will need the App ID and the App Secret for the rails configuration later.

![App ID](http://i.imgur.com/N29cBWS.png)

## Setting Up the Coursemology Rails App

You made it! It probably took like an hour so far. It's definitely not as quick as what the `README.md` file promised. Alright, now onto the rails application.

### Rails Configuration Files

Before loading the database schema and running the application, you will need to configure the application. Start by copying the sample Facebook configuration file and replace the dummy App ID and App Secret with whatever you obtained from Facebook.

    cp sample_config/facebook.yml.sample config/facebook.yml
    vim config/facebook.yml

Your `facebook.yml`'s development section should look somewhat like this

    development:                                                                    
      app_id: '229696980559030'                                                     
      secret_key: '4ab65aab7f3c5e86c8fdd9c254d9b206'

Next, configure `Devise`.

    cp sample_config/devise_initializer.rb.sample config/initializers/devise.rb
    vim config/initializers/devise.rb

Replace `mailer_sender` with the "from" email address that you want to use and modify the omniauth provider such that it looks like this

    config.omniauth :facebook, "229696980559030", '1ab65aab7f3c5e86c8fdd9c254d9b206'

The last configuration file you need to change is the `database.yml` file. Copy the sample configuration file and change the username and password for the development server to whatever you've set for MySQL previously.

    cp config/database.yml.sample config/database.yml
    vim config/database.yml

According to `README.md`, you will need to export these environment variables. Not sure why but this is a blatant security risk. So, do *not* use your personal email account for this:

    export GMAIL_SMTP_USER='your_email@gmail.com'
    export GMAIL_SMTP_PASSWORD='your_password'

### Gems Installation

The gems required for Coursemology are installed using `bundler`.

    gem install bundler 
    bundle install # may take a while

### Database Magic

Lastly, if you performed the above isntructions correctly, the following `rake` commands should run without fail.

    rake db:create # Do it for the first time
    rake db:schema:load
    rake db:seed
    rake db:populate_course_pref
    rake db:gen_fake_data # Creates sample courses and users for you

## Running the Local Server

Once all that data is created and inserted into the database, you may start serving the app using `puma`.

    puma

An user has already been created for you, login with the username `jfdi@academy.com` and with the password `supersecretpass`.

Happy hacking

