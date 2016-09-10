Welcome to the multi-refactory wiki!

https://github.com/shelandy/multi-refactory/tree/processsing-mode
# design goals
* support multiple languages for good integration under emacs+ecb+multi-refactory
** starting from Processing and Ardunio
* maintain compatibility with other software tool, such as Processing-mode under emacs or the built-in IDE of processing or Arduino

# sample project entry for ~/.multi-refrac projects setting file

` [/home/minime/MYPATHTO/MYPROJECT_DIR]
   // multi-refrc template file
`
>   -javafilesonly	// pure Java project
>   //  input files and directories (processed recursively)
>   /home/minime/MYPATHTO/MYPROJECT_DIR
>   /usr/share/java/processing/pde.jar
>   /usr/share/java/processing/core.jar
>   /usr/share/java/processing/methods.jar 
>   //  directory where tag files are stored
>   -refs /home/minime/Xrefs/MYPATHTO/MYPROJECT_DIR
>   //  number of tag files
>   -refnum=10
>   -set cp /home/minime/MYPATHTO/MYPROJECT_DIR
>   -set qcp "${dq}${cp}${dq}" 	// quoted classpath (if it contains spaces)
>   -set jhome "/lib/jvm/java/"
>    //  path of my local version of proessing, eg. /usr/local/processing-3.2.1/ 
>   -set phome "MYPROJECT_DIR"              	
>   -set jbin "${jhome}bin/"
>   -set tmp "/tmp/"  
>   -set tmpsuffix "_output"           
>   -jdkclasspath "${jhome}jre/lib/rt.jar"	// Java run time for xrefactory
>   -classpath ${cp}	// classpath for multi-ref
>   -sourcepath ${cp}	// sourcepath for  multi-ref
>   //  setting for Emacs compile and run
>   -set pcompilefile "${phome}processing-java -classpath ${qcp}  ${dq}${__file}${dq}"
>   -set pcompiledir "${phome}processing-java -classpath ${qcp}  *.pde"
>   -set compilefile "${jbin}javac -classpath ${qcp}  ${dq}${__file}${dq}"
>   -set compiledir "${jbin}javac -classpath ${qcp}  *.pde"
>   -set compileproject "
> 	cd /home/minime/MYPATHTO/MYPROJECT_DIR
> 	ant
> 	"
>   -set runthis "${jbin}java -classpath ${qcp} %s"
>   -set run1 "${jbin}java -classpath ${qcp} MYPROJECT_DIR"
>   // run2 is the Processing run command line
>   -set run2 "${phome}processing-java --force --sketch=${qcp} --run --output=${tmp}MYPROJECT_DIR${tmpsuffix}"
>   -set run5 ""  // an empty run; C-F8 will only compile
>   //  set default to run1
>   -set run ${run2}