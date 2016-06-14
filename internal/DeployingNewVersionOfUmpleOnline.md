# Automated updating of Umple Online jars

Note that the cruise control build process automatically deploys the latest compiler jars. However, it doesn't yet deploy the user interface code for UmpleOnline, nor the Umple Eclipse Update Site. To do this, see below.

# To manually update the UI and other scripting elements including the Umple Update Site

SSH into the cruise server
```
  ssh ralph@cruise.site.uottawa.ca
```

After every successful build on CruiseControl the umpleonline/test server is updated. First test that this works correctly with any changes to UmpleOnline.

Run the following to determine what will be put into production

```
  promoteuol real
```

If all looks good, run the following to put the changes into production

```
  promoteuol real go
```