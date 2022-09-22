Install python3, follow your OS installation instructions. 

Assuming you have R installed, install the reticulate package.  
`install.packages('reticulate')`.  

You need to know your python3 installation folder first, that's how to do it:
* on Unix-based systems: `which python`
* On any system `python3 -c "import sys; print(sys.executable)"`
The directory you need for next steps is called bin.  
With the former of the commands you might have to add /bin to the end of the output, if not present.  
In the latter case, you might get a sub-directory of /bin/, in which case, you have to delete it from the path.  


In the R console, run  
`virtualenv_create(envname = yourpythonenvname, python = _the python path you previously identified_`. 
