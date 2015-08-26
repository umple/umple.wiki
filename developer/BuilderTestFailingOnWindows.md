**FIXME** Is this necessary?

## Introduction

I've found that the BuilderTests fail on Windows. I don't know if it's a quirk due to my system or Windows 7 specifically. I've committed a fix, but in case there are still problems, here's how to troubleshoot it.

## Details

The problem seems to be with the runAnt() method in the Builder class. It attempts to execute Ant by using the Runtime.exec() method. For whatever reason, on my Windows 7 system it requires that ant.bat be called instead of ant (though ant works fine from the command prompt). I've added a simple check that determines if the user is running Windows, and if so, changes the call from ant to ant.bat.

Initially, this didn't fix the problem on my system. By reading the input stream from the process, it turns out that ant was looking for tools.jar in the JRE folder instead of the JDK folder. By copying tools.jar into my JRE folder, I was able to fix it.

If the builder tests still fail for you, the first step is to go to builder.java (not builder\_code.ump - this way, if you mess up the code, you can just recompile all of the Umple files to fix it). Find the runAnt method and uncomment the bufferedreader and println lines. Run the specific tests that fail and note the console output. If the path/name of the buildfile is printed, then ant is running properly and the problem lies elsewhere. If there's an error message from Ant, try to figure out why Ant is complaining. If nothing is being output, then the process is failing to exec, most likely because the exec command is wrong. Try changing it to just ant, or full-path/ant.bat and see if that works. If not, make sure that ant is installed on your system and is on your path.

Currently, runAnt() checks to see if the user is running an unspecified version of Windows. If so, it attempts to run Ant using a different command. This works on Windows 7, but may not for other versions. If it's a version issue problem, then it would be best to add version specific fixes instead of a generic one.

## Update

We have encountered this problem even on MacOS when using an older version of ant. The solution is to check the ant path being used. You can click on 'properties' in the QA pane to see that. Update ant if necessary.