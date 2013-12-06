### Installing

Regarding the error "damaged and can't be opened. You should move it to the Trash.", [issue 590](https://github.com/OpenRefine/OpenRefine/issues/590#issuecomment-24573085)'s `xattr -rd com.apple.quarantine Google\ Refine.app/` worked for me.

### Installing extensions 

Thanks to [this](https://docs.google.com/document/d/137RPfSSMfi0IzRK4NXG3088rHIFnEh40pU68mUhuCUA/edit?hl=en_US) for pointing out that extensions are installed on the Mac at `~/Library/Application Support/Google/Refine/extensions/`. According to [extensions](https://github.com/OpenRefine/OpenRefine/wiki/Installing-Extensions), you can also get to it by clicking "Browse workspace directory" at the bottom of the page at http://localhost:3333.