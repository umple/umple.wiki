Each UCOSP participant is asked to log all the steps they take as they make progress through the semester. This includes difficulties they faced (getting set up, understanding how to model in Umple, using UmpleOnline, code that is difficult to figure out, and development tools that are hard to figure out, or don't seem to work properly). The more log entries added the more we can better get a grip on the usability issues with Umple, and the more we can help future new contributors come up to speed.

Please record entries in reverse chronological order

# Log Entries

## 2018-09-07

2018-09-11
I tried to set up Umple on my machine. I got it working up to the step 3d Additional projects in Eclipse.
I am still getting errors in cruise.umple project after I finish this step. I had no errors after step 3c.
I am planning to confirm during the call what is referred as "Working copy". In particular, project is displayed in Eclipse as "umple master", so I am not sure if it was supposed to be a branch.

I also tried UmpleOnline.

2018-09-11

I have tried to re-configure Eclipse, I believe original errors I had are gone.

I spent time learning more about testing in Umple.
I picked up bug "String constants in constraints generate invalid code #1327". The problem there is that we are not escaping double quotes with a backslash in the resulting Java code:
Instead of 
  //------------------------
  // CONSTRUCTOR
  //------------------------

  public X(String aS1)
  {
    s1 = aS1;
    if (aS1.equals("cat"))
    {
      throw new RuntimeException("Please provide a valid s1 ["cat"object!=s1]");
    }
  }
Should be 
  //------------------------
  // CONSTRUCTOR
  //------------------------

  public X(String aS1)
  {
    s1 = aS1;
    if (aS1.equals("cat"))
    {
      throw new RuntimeException("Please provide a valid s1 [\"cat\"object!=s1]");
    }
  }

I was learning about the overall architecture and trying to find what generates this line. 