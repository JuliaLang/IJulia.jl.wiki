If you are using the Conda installation of Jupyter, and need a newer version of the [CodeMirror](https://github.com/codemirror/CodeMirror) syntax highlighting definitions you can update them as follows:

```julia
using Conda

highlighter = joinpath(
    readchomp(Conda._set_conda_env(`$(joinpath(Conda.PYTHONDIR, "python")) -c "import site; print(site.getsitepackages()[0])"`)),
    "notebook", "static", "components", "codemirror", "mode", "julia", "julia.js"
)

if isfile(highlighter)
    # Change the following to match the version you want to download
    cm_commit = "772d09e697612889ec5dbed2cc058e754232c29d" # v5.56.0
    highlighter_url = "https://raw.githubusercontent.com/codemirror/CodeMirror/" * cm_commit * "/mode/julia/julia.js"
    download(highlighter_url, highlighter)
end
```