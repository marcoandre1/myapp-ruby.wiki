Welcome to the myapp-ruby wiki!

# Setup
I use **Windows Subsystem for Linux** (WSL) and to get this project running is not an easy task if you come from a Windows environment. However, like me, it's possible. You may want to take a look at the [Install Ruby On Rails on Windows 10](https://gorails.com/setup/windows/10) tutorial to get started.

## Follow up 2020 
I didn't run the project for over a year or so. I had a lot of wrong settings and here I go step-by-step and explain what I did in order to get the application up and running.

## Installing the Windows Subsystem for Linux
I was able to start my Ubuntu machine with no problem. Be sure to keep your password!

## Installing Ruby
> Note: I might have started by deleting the `.rbenv` file/folder because I wanted to be sure to update with no errors: `rm -rf .RBENV` _(or something similar.)_
I had to install Ruby all over again. I followed the tutorial and everything went smooth. Except for one thing. I have a special **zsh** setup and I had to do the same for `.zshrc` instead of `.bashrc` because it wouldn't recogize the `rbenv` command:
```console
cd
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
exec $SHELL

git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
exec $SHELL

rbenv install 2.7.1
rbenv global 2.7.1
ruby -v
```

## Configuring Git
I had to configure GIT all over again. Actually, I am not sure if I had previously done this step because I did't notice any SSH key related to my Ubuntu machine on Github. Everything went well, except for the fact that the generated key is ridiculously long and I didn't want to write it down. After some search, I figure I could copy it to a file available in my Windows machine using [9. Use Standard Output with Redirection Operator](https://www.tecmint.com/13-basic-cat-command-examples-in-linux/). So I did the following command:
```console
cat ~/.ssh/id_rsa.pub > /mnt/c/code/id_rsa.pub
```
I was able to copy/paste from Windows to Github easily after that.

## Installing Rails
I had no problems with this step but it's worth mentionning that I wanted to update `myapp`. I had some issues because it doesn't seem to be a straightforward process. I deleted the `.ruby-version` file in the project and the `Gemfile.lock` file. Then, I manually changed the ruby version on the `Gemfile` file. Finally, I ran the following commands:
```
rake rails:update
```
- You might need to run other commands like `bundle install`, `bundle update`, `gem install bundler` _(I don't remember very well what I did, sorry)_.
- For more info, see [Upgrading Ruby on Rails](https://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html)

## Setting Up MySQL
This was the hardest part... I tried to run `myapp` from tipping `rails server` but it didn't work. Some kind of connection error to database prevented me from obtaining the nice looking ruby on rails start page at `localhost:3000`.

I decided to look at the mysql installation. I tried tipping `mysql` and I had connection errors. In the end, what I did is that I uninstall/install mysql all over again. It did't solve all my problems but here is what I suggest you can do if you have problems:

### Uninstall/install mysql-server
```console
apt-get purge mysql-server
apt-get install mysql-server
```
- For more info, see [how to get mysql.sock file, mistakenly deleted from “/mysql/tmp/”](https://serverfault.com/questions/617098/how-to-get-mysql-sock-file-mistakenly-deleted-from-mysql-tmp).

### Modify the my.cnf file
```console
sudo vi /etc/mysql/my.cnf
```
My `my.cnf` file was almost empty. I added the following lines:
```
[client]
port    = 3306
socket  = /var/run/mysqld/mysqld.sock

[mysqld]
# Basic Settings
user      = mysql
pid-file  = /var/run/mysqld/mysqld.pid
socket    = /var/run/mysqld/mysqld.sock
port      = 3306
basedir   = /usr
datadir   = /var/lib/mysql
tmpdir    = /tmp

# Listening IP
bind-address            = 127.0.0.1
```
- Again, take a look at [how to get mysql.sock file, mistakenly deleted from “/mysql/tmp/”](https://serverfault.com/questions/617098/how-to-get-mysql-sock-file-mistakenly-deleted-from-mysql-tmp) and [rhtyd/my.cnf](https://gist.github.com/rhtyd/d59078be4dc88123104e) for an example of `my.cnf` file.

### Gain access to database
- At this point I was getting the `denied access` message. So I was closer!
- I followed the answer from [MySQL Error: : 'Access denied for user 'root'@'localhost'](https://stackoverflow.com/questions/41645309/mysql-error-access-denied-for-user-rootlocalhost):
- `sudo vi /etc/mysql/my.cnf`
- Add skip-grant-tables under [mysqld]
- Restart Mysql (with the command `sudo service mysql stop` and then `sudo service mysql start`)
- You should be able to login to mysql now using the below command `mysql -u root -p`
- Run mysql> flush privileges;
- Set new password by `ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewPassword';`
- Go back to `/etc/my.cnf` and remove/comment skip-grant-tables
- Restart Mysql
- Now you will be able to login with the new password mysql -u root -p

## Final Steps
- I had to change my `username/password`, in the `config/database.yml`. To do this, I opened the project with vscode, because the project was at `C:\code\myapp`:
```
default: &default
  adapter: mysql2
  encoding: utf8
  pool: <%= ENV.fetch("RAILS_MAX_THREADS") { 5 } %>
  username: root
  password: test
  host: localhost
```
- Finally, I was able to run the project again (from Ubuntu):
```
cd /mnt/c/myapp
rails server
```
- You can now visit http://localhost:3000 to view your new website!

## Shutdown
You can shutdown you `wsl` by simply tipping `exit` and enter!


