1. Install WinPython: download it from [http://winpython.github.io/](http://winpython.github.io/)

2. Install Julia: download it from [https://julialang.org/downloads/](https://julialang.org/downloads/)

3. Open Julia and install IJulia: `import Pkg; Pkg.add("IJulia")`

4. Copy Julia kernel to jupyter kernels' directory:

`XCOPY %USERPROFILE%\AppData\Roaming\jupyter\kernels\julia-1.1  %WINPYDIR%\share\jupyter\kernels /E`

Obs.: WINPYDIR is the environment variable that points to Python's folder. 

Ex.: `..\WinPython-<VERSION>\python-<VERSION>`

5. Run Jupyter Notebook from WinPython dir: `..\WinPython-<VERSION>\Jupyter Notebook.exe`