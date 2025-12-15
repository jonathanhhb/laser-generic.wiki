# Prologue

Many, many alternatives were tried before arriving at this workflow.

Pros:
- It works.

Cons:
- It requires sphinx, when the official build system now uses mkdocs
- It uses a manually regenerated top level index.rst (doctree)
- It's not fully automated (yet)
- It can't/doesn't follow MD links so at least 1 bit of doc (contributing.md) is not included.
- We have to manually "hide" the Sxx.py submodules.

# Steps

1) Edit the `source/converted` section of `sphinx/index.rst` so that the list of files matches the latest docs/**/*.md. 

1b) There is a script to do this, theoretically, in `sphinx/scripts/generate_docs_mod.py`, though that is intended to create the section that goes there, not actually edit the file directly. Would be trivial to make it edit in place.

2) Build the sphinx pdf docker building image:

```
docker build . -f laserodocs_sphinx/Dockerfile -t laser-docs:latest
```

3) Run the build:

```
docker run --rm -v "$(pwd)":/docs -w /docs/sphinx laser-docs:latest latexpdf
```

3b) Optionally purge all previous build artifacts:

```
rm -rf sphinx/_build
rm -rf sphinx/.doctrees
rm -rf sphinx/source/converted/*
rm -rf sphinx/source/autoapi/*
```

4) Inspect pdf file and upload to CustomGPT.

```
sphinx/_build/latex/LASER-GENERIC.pdf
```

