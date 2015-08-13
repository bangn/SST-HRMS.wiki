###Install XCode command line tools
    xcode-select --install

###Setup RVM
https://rvm.io/rvm/install

The basic command to install RVM is:

    \curl -L https://get.rvm.io | bash -s 

Ensure you have RubyGems v 1.8.25 by running:

    rvm rubygems 1.8.25 

Ensure you have Bundler v 1.3.5 by running:

    gem install bundler -v 1.3.5 

###Setup MySQL
    brew update 
    # enable ability to see old versions 
    brew tap homebrew/boneyard 
    # shows all version of mysql 
    brew versions mysql 
    # pick the version 5.6.x and note the git commit for this version 
    cd /usr/local/Library/Formula && git checkout _git_commmit_ /usr/local/Library/Formula/mysql.rb 
    brew install mysql 
    unset TMPDIR 
    mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp 

###Put the following into your my.cnf

Your
    my.cnf 
can be put in multiple locations, but the only one that overrides a brew-based install of mysql is 
    ~/.my.cnf.

    cat >$HOME/.my.cnf << EOF 
    [mysqld]  

    # SAFETY #  
    sql_mode=NO_AUTO_VALUE_ON_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES EOF 

###Install QT for webkit scenarios tests
    brew install qt 

###XVFB
If you're on OSX Mountain Lion, you'll need to install XQuartz.

You may need to add the bin directory containing xvfb into your PATH, to do this, add the following to your bash profile vim ~/.bashrc:
    PATH=$PATH:/opt/X11/bin 

###install imagemagick
    cd /usr/local/Library/Formula && git checkout 321b293 /usr/local/Library/Formula/imagemagick.rb 
    brew install imagemagick 

Note: If the rmagick gem is not installing, you may need to create the following links for ImageMagick.
    cd /usr/local/Cellar/imagemagick/6.8.0-10/lib/ 
    ln -s libMagick++-Q16.7.dylib   libMagick++.dylib 
    ln -s libMagickCore-Q16.7.dylib libMagickCore.dylib 
    ln -s libMagickWand-Q16.7.dylib libMagickWand.dylib 

###Install Firefox

As of this writing, the selenium-driver gem has been updated to support Firefox v20.0
