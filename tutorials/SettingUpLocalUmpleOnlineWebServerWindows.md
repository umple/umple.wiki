This page is for Windows users developing Umple. It explains how to create a local UmpleOnline web server on a Windows machine in Apache as an alternative to [step 3b in the UmpleOnline setup instructions](SettingUpLocalUmpleOnlineWebServer).

You will still need to follow the [other UmpleOnline instructions](SettingUpLocalUmpleOnlineWebServer).

The following instructions assume you are using Apache.

## Prerequisite: Following [steps 1 and 2 in the UmpleOnline setup instructions](SettingUpLocalUmpleOnlineWebServer).

The instructions on this page assume that you have cloned Umple from github, have done a full build and have installed relevant software as per [the general UmpleOnline setup instructions](SettingUpLocalUmpleOnlineWebServer).

## Step A: Locate your Apache httpd.conf file

Locate the following file (it may change as Windows or Apache changes)

```
  cd /apachedirectory/conf
```

## Step B: Edit the httpd.conf file to add a virtual host

You will need to change the permission settings for the file.

Search for:

```
#LoadModule rewrite_module modules/mod_rewrite.so
```

Replace with:

`LoadModule rewrite_module modules/mod_rewrite.so`

Search for DocumentRoot and point it to your UmpleOnline code.

Search for
```
<Directory>
```
and point it to your UmpleOnline code.

Search for:

```
DirectoryIndex index.html
```

Replace with:

```
DirectoryIndex index.html index.php
```

Search for:

```
AddType application/x-gzip .gz .tgz
```

Add the following below it:

```
AddType application/x-httpd-php .php
AddType application/x-httpd-php-source .phps
```

Search for:

```
#Include conf/extra/http-vhosts.conf
```

Replace with:

```
Include conf/extra/http-vhosts.conf
```

Add a virtual host to point to the umpleonline directory in your working copy.

Search for 'Virtual hosts' in the file.

Add the following: (making sure that you specify your path where it says 'path/to')

```
# Virtual hosts

<VirtualHost 127.0.0.1:80>   
   DocumentRoot "path/to/umpleonline"   
   ServerName cruise.local
</VirtualHost>
```

## Step C. Restart Apache

Restart Apache and in your browser, go to http://127.0.0.1/umple.php

If all you see if the source code, make sure that PHP is installed.


## Troubleshooting

If you are unable to edit or save changes to the `*`.conf files:

Right click on the file -> Select the Security tab -> Click Edit

Select Users -> Modify the Allow -> Click OK

Also, remember to ensure that the path variables are added for Apache and PHP.

You can verify by going to:

Start -> Right click on Computer -> Click on Properties

Select the Advanced tab -> Click on Environment Variables

Check PATH in User variables.

If you have problems, consider editing the 'httpd-vhosts.conf' file to specify the virtual host there.