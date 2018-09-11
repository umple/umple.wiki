Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## 2018-09-08

Whew. Finished all the setup steps for Umple, including the plugin and web app. Eclipse tests all pass now too; I was able to fix thousands of failing tests with another `ant -Dmyenv=local` as suggested in the setup page.

Below are some special steps I took to install specific versions of PHP and Ruby in WSL:

### Installing ruby-2.2.3
```
# Add RVM to PATH
echo 'export PATH=$PATH:/usr/share/rvm/bin/rvm' >> ~/.bashrc

# If you aren't always running in login shell (my version of WSL doesn't), a workaround is to source the script file
echo 'source /usr/share/rvm/scripts/rvm' >> ~/.bashrc

# Set bash profile
source ~/.bashrc

# Install ruby-2.2.3 and set it to the default version
rvm install ruby-2.2.3
rvm --default use 2.2.3

# This should tell you that you have version 2.2.3
ruby -v
```

### Installing php-5.6.17
```
# Install dependencies for compilation
sudo apt-get install build-essential libxml2-dev

# Download and extract php release tarball
wget -O /tmp/php-5.6.17.tar.gz http://ca1.php.net/get/php-5.6.17.tar.gz/from/this/mirror
tar -xvzf /tmp/php-5.6.17.tar.gz -C /tmp/

# Compile and install from the source
pushd /tmp/php-5.6.17
./configure --enable-sockets # this option is needed for socket methods
make
sudo make install
popd

# Cleanup
rm /tmp/php-5.6.17.tar.gz

# This should tell you that you have version 5.6.17
php -v
```

### Other comments
* Took a brief look at the design philosophy and user manual. Will still need to run through some Umple examples.